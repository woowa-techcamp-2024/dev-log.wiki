
<img width="1582" alt="image" src="https://github.com/user-attachments/assets/f6af710b-1f8c-46b8-b7ed-a470c110ee63">


<img width="992" alt="image" src="https://github.com/user-attachments/assets/eedb6ccb-d330-43c6-8f5f-ced715a1c592">
<img width="819" alt="image" src="https://github.com/user-attachments/assets/6776a7cd-857a-4c25-91eb-142fd6d9e5f2">


## AWS NACL과 Security Group 차이?

nacl : 서브넷 단위로 적용

sg : 인스턴스 단위로 적용

**같은 서브넷끼리 통신할 때 : Security Group 정책을 거치면서 통신**

**다른 서브넷끼리 통신할 때 : NACL의 정책을 먼저 거친 후 , Security Group의 정책을 거치면서 통신**

## aws vpc 가 10.0.0.0 이어야하는 이유 10으로 시작해야되는 이유?

사설 ip 대역에 해당되기 때문

- IPv4
    - 10.0.0.0 ~ 10.255.255.255(10.0.0.0/8)
    - 172.16.0.0 ~ 172.31.255.255(172.16.0.0/12)
    - 192.168.0.0 ~ 192.168.255.255(192.168.0.0/16)