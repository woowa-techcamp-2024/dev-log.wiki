## VPC

VPC 는 리전(region)기반 서비스입니다.
AWS 에는 리전(Region) 기반 서비스와 데이터센터(AZ) 기반 서비스와 로컬 존(Local Zone) 기반 서비스가 있습니다.
VPC 는 리전 기반이고, 서브넷과 ec2와 eni는 데이터센터 기반 서비스입니다.

VPC 내부에 서브넷이 있고 서브넷 안에 ec2가 있는 구조입니다.

![how-it-works](https://github.com/user-attachments/assets/d16d2069-dd0d-4acb-a0bd-136e6e184129)

*이미지 출처: [AWS Document]:(https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)*