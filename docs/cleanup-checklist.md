# AWS 자원 정리 체크리스트

> 공개 제출본에서는 AWS 계정 번호, IAM 사용자 식별값과 공인 IP를 가렸다.

실습일 2026-12-24~25 · 서울 리전 `ap-northeast-2`

## 1. 만든 자원과 삭제 결과

시간은 한국 시간(KST)으로 표시했다.

| 자원 | ID 또는 이름 | 생성 시각(12월 25일) | 비용 발생 시점 | 정리 결과 |
| --- | --- | --- | --- | --- |
| EC2 | `i-0cf9088137eedf839` | 11:34:37 | 서버 실행 시 | 종료됨 |
| 키페어 | `key-08bf2dac59bdd9ca7` (`practice-key`) | 11:32:56 | 무료 | 삭제 |
| 최초 키페어 | `key-061284f91bf73e0ed` (`practice-key`) | 11:28:32 | 무료 | 교체 후 삭제 |
| EBS | `vol-00d091b7d323c2e34` | 11:34:38 | 디스크 생성부터 삭제까지 | 자동 삭제 |
| 보안 그룹 | `sg-059866fcb9d687412` | 11:34:33 | 무료 | 삭제 |
| 공인 IPv4 | `EC2_PUBLIC_IP` | 해당 없음 | IP 할당 시 | 해제 |

## 2. 비용 확인

| 항목 | 비용 |
| --- | ---: |
| EC2 `t3.micro` | $0.013/시간 |
| 공인 IPv4 | $0.005/시간 |
| EBS gp3 8GiB | 약 $0.001/시간 |
| **1시간 예상 합계** | **$0.019** |

서버를 만든 뒤 종료하기까지 약 17분이 걸렸다. 크레딧 적용 전 예상 비용은 약 $0.0055이며, 실습 전 확인한 무료 크레딧은 $100이었다. 예상 직접 결제액은 $0이다. 실제 청구액은 확인하지 않았다.

요금 기준 확인일 2026-12-25. [EC2](https://aws.amazon.com/ec2/pricing/on-demand/) · [EBS](https://aws.amazon.com/ebs/pricing/) · [서울 리전 참고 요율](https://aws.amazon.com/ko/blogs/tech/welcom-to-the-kiro-crew/) · [IPv4](https://aws.amazon.com/vpc/pricing/) · [보안 그룹](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html) · [무료 플랜](https://aws.amazon.com/free/free-tier-faqs/)

## 3. 정리 후 다시 확인

2026-12-25 11:54 KST 확인.

- [x] EC2 상태 `terminated`(종료됨), 공인 IP 없음
- [x] EBS 볼륨 0개
- [x] AWS 키페어 0개, 맥에 저장한 키 파일도 삭제
- [x] 실습용 보안 그룹 삭제, 기존 `default` 그룹만 남음
- [x] EC2에 연결된 네트워크 인터페이스와 Elastic IP 각각 0개

<details>
<summary>자원 생성 시각 및 삭제 확인 명령·출력</summary>

**EBS 생성 시각 확인**

```text
~ $ aws ec2 describe-volumes --volume-ids vol-00d091b7d323c2e34 --region ap-northeast-2 --query "Volumes[0].[VolumeId,CreateTime,Size,VolumeType,State]" --output text
vol-00d091b7d323c2e34    2026-12-25T02:34:38.080000+00:00    8    gp3    in-use
```

**EC2 상태 재조회**

```text
~ $ aws ec2 describe-instances --instance-ids i-0cf9088137eedf839 --region ap-northeast-2 --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]" --output text
i-0cf9088137eedf839    terminated    None
```

**키페어와 보안 그룹 삭제**

```text
~ $ aws ec2 delete-key-pair --key-pair-id key-08bf2dac59bdd9ca7 --region ap-northeast-2
{
    "Return": true,
    "KeyPairId": "key-08bf2dac59bdd9ca7"
}
~ $ aws ec2 delete-security-group --group-id sg-059866fcb9d687412 --region ap-northeast-2
{
    "Return": true,
    "GroupId": "sg-059866fcb9d687412"
}
```

**EBS 개수, 키페어 개수, 보안 그룹 목록**

```text
~ $ aws ec2 describe-volumes --region ap-northeast-2 --query "length(Volumes)" --output json && aws ec2 describe-key-pairs --region ap-northeast-2 --query "length(KeyPairs)" --output json && aws ec2 describe-security-groups --region ap-northeast-2 --query "SecurityGroups[].[GroupId,GroupName]" --output text
0
0
sg-052f0bd52231bf083    default
```

**추가 네트워크 자원 확인**

```text
~ $ aws ec2 describe-network-interfaces --region ap-northeast-2 --filters Name=attachment.instance-id,Values=i-0cf9088137eedf839 --query "length(NetworkInterfaces)" --output json && aws ec2 describe-addresses --region ap-northeast-2 --query "length(Addresses)" --output json && date -u +%FT%TZ
0
0
2026-12-25T02:54:22Z
```

**로컬 키 삭제 확인**

```text
practice-key.pem: absent
practice-key.pem.pub: absent
2026-12-25T02:54:32Z
```

</details>

## 4. CloudTrail 작업 기록

CloudTrail에서 같은 인스턴스를 만든 사람과 종료한 사람이 모두 실습용 계정인지 확인했다.

| 작업 | 시간 (KST) | 사용자 | 인스턴스 ID |
| --- | --- | --- | --- |
| RunInstances (생성) | 11:34:37 | practice-user | `i-0cf9088137eedf839` |
| TerminateInstances (종료) | 11:51:51 | practice-user | `i-0cf9088137eedf839` |

<details>
<summary>CloudTrail 실제 조회 명령과 출력</summary>

```text
~ $ aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-0cf9088137eedf839 --query 'Events[?EventName==`RunInstances` || EventName==`TerminateInstances`].[EventTime,EventName,Username,Resources[?ResourceName==`i-0cf9088137eedf839`].ResourceName|[0]]' --output text
2026-12-25T02:51:51+00:00    TerminateInstances    practice-user    i-0cf9088137eedf839
2026-12-25T02:34:37+00:00    RunInstances    practice-user    i-0cf9088137eedf839
```

**보안 그룹 생성 및 삭제 기록**

```text
~ $ aws cloudtrail lookup-events --region ap-northeast-2 --lookup-attributes AttributeKey=ResourceName,AttributeValue=sg-059866fcb9d687412 --query 'Events[].[EventTime,EventName,Username]' --output text
2026-12-25T02:52:41+00:00    DeleteSecurityGroup    practice-user
2026-12-25T02:34:37+00:00    RunInstances    practice-user
2026-12-25T02:34:35+00:00    AuthorizeSecurityGroupIngress    practice-user
2026-12-25T02:34:33+00:00    CreateSecurityGroup    practice-user
```

</details>

실습용 IAM 계정은 동료 평가에서 사용할 수 있도록 유지했다. 비용이 발생할 수 있는 실습용 서버 자원은 정리했다.
