# 실습 중 문제와 해결 방법

> 공개 제출본에서는 AWS 계정 번호, IAM 사용자 식별값과 공인 IP를 가렸다.

## 1. 키페어 파일을 찾지 못함

**문제** · EC2에 접속하는 데 필요한 PEM 파일이 다운로드되지 않았다.

```text
Download event not confirmed
```

**해결** · AWS의 기존 키페어를 삭제했다. 맥에서 새 키를 만든 뒤 공개 키를 AWS에 등록했다.

```text
~ $ aws ec2 delete-key-pair --key-pair-id key-061284f91bf73e0ed --region ap-northeast-2
{
    "Return": true,
    "KeyPairId": "key-061284f91bf73e0ed"
}
```

**결과** · 새 키페어 `key-08bf2dac59bdd9ca7`로 SSH 접속에 성공했다.

## 2. SSH 연결이 막힘

**문제** · 맥의 제한된 실행 환경에서 서버 접속이 막혔다.

```text
ssh: connect to host EC2_PUBLIC_IP port 22: Operation not permitted
```

**해결** · 네트워크 사용이 허용된 환경에서 다시 접속했다.

**결과** · EC2의 호스트 이름과 접속 사용자, Python 버전을 확인했다.

```text
Warning: Permanently added 'EC2_PUBLIC_IP' (ED25519) to the list of known hosts.
ip-172-31-38-131
ubuntu
Python 3.14.4
```

## 3. Nginx 설치 중 안내 메시지

**문제** · 설치 과정에서 일반 입력 화면을 열 수 없다는 메시지가 나왔다. 설치 프로그램이 자동 입력 없는 모드로 바뀌었다.

<details>
<summary>실제 메시지</summary>

```text
debconf: unable to initialize frontend: Dialog
debconf: (Dialog frontend will not work on a dumb terminal, an emacs shell buffer, or without a controlling terminal.)
debconf: falling back to frontend: Readline
debconf: unable to initialize frontend: Readline
debconf: (This frontend requires a controlling tty.)
debconf: falling back to frontend: Teletype
debconf: unable to initialize frontend: Teletype
debconf: (This frontend requires a controlling tty.)
debconf: falling back to frontend: Noninteractive
```

</details>

**확인** · 설치가 끝난 뒤 설정 검사와 웹 응답을 확인했다.

**결과** · Nginx는 정상 실행됐고 웹페이지가 HTTP 200 OK를 반환했다.

## 4. Compute Optimizer 권한 오류

**문제** · AWS 콘솔에서 서버 성능 추천 기능을 조회할 권한이 없다는 오류가 표시됐다.

```text
User: arn:aws:iam::AWS_ACCOUNT_ID:user/practice-user is not authorized to perform: compute-optimizer:GetEnrollmentStatus on resource: * because no identity-based policy allows the compute-optimizer:GetEnrollmentStatus action
```

**해결** · 실습에 필요 없는 기능이므로 추가 권한 없이 진행했다.

**결과** · EC2 생성, SSH 접속, 웹 응답 테스트에 성공했다.
