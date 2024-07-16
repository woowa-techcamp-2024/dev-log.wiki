## 이번 주에 배운 것

이번주에는 리플렉션이랑 JVM 을 배웠습니다.

리플렉션에서 어노테이션을 가져와서 클래스 혹은 메서드를 체크하고 실행시키는 것을 배워서 이번주 구현에 적용할 수 있겠다 싶었습니다.

## 리플렉션을 미션 구현에 적용
```java
	public Map<HttpEndPoint, Function<Void, RenderData>> getHandlers(HttpHandleType type) {
		Map<HttpEndPoint, Function<Void, RenderData>> handlers = new HashMap<>();
		try {
			Class<?>[] classes = componentScanner.getClasses(packageName);
			Arrays.stream(classes)
				.filter(handlerClass -> handlerClass.isAnnotationPresent(HttpHandler.class))
				.forEach(handlerClass -> registerHandlerMethods(handlers, handlerClass, type));
		} catch (Exception e) {
			throw new RuntimeException("패키지에서 핸들러 클래스를 로드하지 못했습니다: " + packageName, e);
		}
		return handlers;
	}

	private void registerHandlerMethods(Map<HttpEndPoint, Function<Void, RenderData>> handlers,
		Class<?> handlerClass, HttpHandleType type) {
		try {
			Object handlerInstance = dependencyFactory.createHandlerInstance(handlerClass);
			Arrays.stream(handlerClass.getMethods())
				.filter(method -> method.isAnnotationPresent(HttpFunction.class))
				.forEach(method -> {
					HttpFunction httpFunction = method.getAnnotation(HttpFunction.class);
					if (httpFunction.type() == type) {
						HttpEndPoint endPoint = new HttpEndPoint(httpFunction.path(), httpFunction.method());
						Function<Void, RenderData> handlerFunction = createHandlerFunction(handlerInstance, method);
						handlers.put(endPoint, handlerFunction);
					}
				});
		} catch (Exception e) {
			throw new RuntimeException("클래스에 대한 핸들러 메서드를 등록하지 못했습니다: " + handlerClass.getName(), e);
		}
	}
```

제가 구현한 HttpHandlerRegistry 의 일부 메서드입니다.

getClasses 로 가져온 클래스 리스트를 순회하면서 클래스에 HttpHandler 어노테이션이 있는지 체크합니다.

또한 해당 클래스 내부 메서드를 순회하며 HttpFunction 어노테이션이 있는지 체크합니다.

HttpFunction 의 value 로 HttpEndPoint 를 생성하고 최종적으로 Function 을 생성하여 handlers 에 put 하는 게 주요 골자입니다.
