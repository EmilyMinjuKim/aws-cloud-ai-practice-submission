# AWS 서버와 AI API 실습 기록

> 공개 제출본에서는 AWS 계정 번호, IAM 사용자 식별값과 공인 IP를 가렸다.

실습일 2026-12-24~25 · 서울 리전 `ap-northeast-2`

## 1. AWS 계정 준비

| 항목 | 설정 및 확인 결과 |
| --- | --- |
| AWS 요금제 | 무료 플랜, 남은 크레딧 $100, 183일 |
| MFA(다중 인증) | 루트 계정에 휴대폰 인증 앱 `root-phone` 등록 |
| 실습 계정 | `practice-user` |
| 리전 | 서울 (Asia Pacific (Seoul)) |
| 예상 비용 | 1시간에 약 $0.019, 무료 크레딧 적용 시 예상 결제액 $0 |

비용 계산은 [자원 정리 체크리스트](cleanup-checklist.md)에 정리했다. 무료 플랜이므로 유료 플랜의 예산 알림은 해당 없다.

실습 계정에 EC2 관리(`AmazonEC2FullAccess`), CloudShell 사용(`AWSCloudShellFullAccess`), CloudTrail 조회(`AWSCloudTrail_ReadOnlyAccess`) 권한을 부여했다. 첫 로그인 때 비밀번호를 바꾸는 권한(`IAMUserChangePassword`)도 함께 부여했다.

콘솔에서 `practice-user @ AWS_ACCOUNT_ID` 표시를 확인했다. CloudShell에서 아래 명령을 실행해 실습 계정이 맞는지 확인했다.

```text
~ $ aws sts get-caller-identity
{
    "UserId": "IAM_USER_ID",
    "Account": "AWS_ACCOUNT_ID",
    "Arn": "arn:aws:iam::AWS_ACCOUNT_ID:user/practice-user"
}
```

## 2. EC2 만들기와 SSH 접속

| 항목 | 설정값 |
| --- | --- |
| 서버 이름 / 종류 | `practice-ec2` / `t3.micro` |
| 인스턴스 ID | `i-0cf9088137eedf839` |
| 생성 시각 | 2026-12-25 11:34:37 KST |
| 운영체제 / 저장 공간 | Ubuntu 26.04 LTS / EBS 8GiB |
| EBS ID | `vol-00d091b7d323c2e34` |
| 공인 IP | `EC2_PUBLIC_IP` |
| 보안 그룹 ID | `sg-059866fcb9d687412` |
| SSH 허용 범위 | 내 IP `MY_PUBLIC_IP/32`만 허용 |
| 키페어 | `practice-key` / `key-08bf2dac59bdd9ca7` |
| 키페어 등록 시각 | 2026-12-25 11:32:56 KST |
| 키 보관 위치 | `/private/tmp/emily-aws-practice-keys/practice-key.pem` |

추가 CPU 사용 요금이 발생하지 않도록 Standard 모드를 선택했다.

최초 키페어 `key-061284f91bf73e0ed`의 파일을 내려받지 못해 삭제했다. 맥에서 새 키를 만들고 공개 키만 AWS에 등록했다. [오류와 해결 과정](troubleshooting.md#1-키페어-파일을-찾지-못함)

**방화벽 확인 결과**

```text
sg-059866fcb9d687412 (launch-wizard-1)
sgr-05571c06ea1b53ff0
22
TCP
MY_PUBLIC_IP/32
```

**키 파일 권한 확인 및 접속 결과**

```text
$ ls -l /private/tmp/emily-aws-practice-keys/practice-key.pem
-r--------@ 1 minjyuus  wheel  2602 Dec 25 11:31 /private/tmp/emily-aws-practice-keys/practice-key.pem
$ ssh -o BatchMode=yes -o ConnectTimeout=12 -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/private/tmp/emily-aws-practice-keys/known_hosts -i /private/tmp/emily-aws-practice-keys/practice-key.pem ubuntu@EC2_PUBLIC_IP 'hostname; whoami; python3 --version'
Warning: Permanently added 'EC2_PUBLIC_IP' (ED25519) to the list of known hosts.
ip-172-31-38-131
ubuntu
Python 3.14.4
```

키 파일을 나만 읽도록 제한했다. 접속 후 서버의 이름과 사용자 `ubuntu`가 표시되어 접속 성공을 확인했다.

## 3. 웹 서버 테스트

Nginx를 설치하고 `/var/www/html/index.html`에 간단한 페이지를 만들었다.

```text
$ sudo apt-get update && sudo apt-get install -y nginx && sudo systemctl enable --now nginx
Setting up nginx (1.28.3-2ubuntu1.16) ...
 * Upgrading binary nginx
   ...done.
Synchronizing state of nginx.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nginx
```

<details>
<summary>HTML 페이지 작성 명령</summary>

```bash
cat <<'HTML' | sudo tee /var/www/html/index.html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>AWS Cloud Practice</title></head>
<body><h1>AWS Cloud Practice</h1><p>Nginx is running on EC2 in Seoul.</p></body>
</html>
HTML
```

</details>

```text
$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
$ systemctl is-active nginx
active
```

EC2 내부에서 웹페이지 응답을 확인했다.

```text
$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Fri, 25 Dec 2026 02:39:56 GMT
Content-Type: text/html
Content-Length: 191
Last-Modified: Fri, 25 Dec 2026 02:39:56 GMT
Connection: keep-alive
ETag: "6b2dd77c-bf"
Accept-Ranges: bytes
```

**결과** · `HTTP 200 OK`로 웹 서버가 정상 응답하는 것을 확인했다.

## 4. AI API 테스트

| 항목 | 내용 |
| --- | --- |
| 서비스 | GroqCloud |
| AI 모델 | GPT-OSS 20B (`openai/gpt-oss-20b`) |
| Python | 3.14.4 (표준 라이브러리 사용) |
| API 키 이름 | `aws-ec2-practice` (7일 유효) |
| 질문 | 한 문장으로 클라우드 서버를 소개해 주세요. |
| 응답 | HTTP 200 |
| 사용량 | 입력 84, 출력 77, 합계 161토큰 |

Groq은 결제 수단 등록 없이 무료로 AI API를 테스트할 수 있어 선택했다. [무료 한도](https://console.groq.com/docs/rate-limits)

Groq은 일반적인 질문과 답변을 기본적으로 저장하지 않지만, 장애나 악용 조사 등의 경우 최대 30일 보관할 수 있다. 이번에는 민감한 정보가 없는 질문을 보냈다. [데이터 정책](https://console.groq.com/docs/your-data) · [개인정보 안내](https://trust.groq.com/faq)

### API 키 설정

키 값이 파일이나 명령 기록에 남는 것을 피하기 위해 화면에 보이지 않게 입력하여 환경변수 `AI_API_KEY`로 전달했다. 실행 중에는 프로그램의 환경에 존재하며, 실행 후 삭제했다.

```bash
trap 'unset AI_API_KEY' EXIT
read -rsp 'Groq API key (hidden): ' AI_API_KEY
export AI_API_KEY
python3 call_once.py
unset AI_API_KEY
```

### AI 호출 결과

```bash
ssh -t -i /private/tmp/emily-aws-practice-keys/practice-key.pem ubuntu@EC2_PUBLIC_IP 'bash ~/cloud-practice/run_once.sh'
```

> 클라우드 서버는 언제 어디서나 인터넷을 통해 확장 가능한 컴퓨팅 자원과 스토리지를 제공해, 기업과 개발자가 물리적 인프라 없이도 손쉽게 애플리케이션을 배포하고 관리할 수 있도록 해주는 서비스입니다.

<details>
<summary>실제 HTTP 응답 및 JSON 원문</summary>

```text
AI_API_KEY is set: 1
[Request] {"model": "openai/gpt-oss-20b", "messages": [{"role": "user", "content": "한 문장으로 클라우드 서버를 소개해 주세요."}], "max_completion_tokens": 256, "reasoning_effort": "low"}
[HTTP] 200
{"id":"chatcmpl-40f83ec5-c872-4e6e-bbcd-030dcd1213f8","object":"chat.completion","created":1798166844,"model":"openai/gpt-oss-20b","choices":[{"index":0,"message":{"role":"assistant","content":"클라우드 서버는 언제 어디서나 인터넷을 통해 확장 가능한 컴퓨팅 자원과 스토리지를 제공해, 기업과 개발자가 물리적 인프라 없이도 손쉽게 애플리케이션을 배포하고 관리할 수 있도록 해주는 서비스입니다.","reasoning":"Need one sentence in Korean."},"logprobs":null,"finish_reason":"stop"}],"usage":{"queue_time":0.157075661,"prompt_tokens":84,"prompt_time":0.004085289,"completion_tokens":77,"completion_time":0.08081224,"total_tokens":161,"total_time":0.084897529,"completion_tokens_details":{"reasoning_tokens":7}},"usage_breakdown":null,"system_fingerprint":"fp_e23fc997ca","x_groq":{"id":"req_01manhh4xces3s56wd76c35hkz","seed":1147332165},"service_tier":"on_demand"}

AI_API_KEY is unset: 1
```

</details>

### API 키 정리 확인

```text
AI_API_KEY present in verification shell: 0
/home/ubuntu/.bash_history: absent
/home/ubuntu/.bashrc: key-pattern matches=0
/home/ubuntu/.profile: key-pattern matches=0
/home/ubuntu/cloud-practice/call_once.py: key-pattern matches=0
/home/ubuntu/cloud-practice/run_once.sh: key-pattern matches=0
/home/ubuntu/cloud-practice/ai-response.log: key-pattern matches=0
Total key-pattern matches: 0
```

변수는 해제됐고 검사한 파일과 셸 기록에서 키 값은 발견되지 않았다.

## 5. 자원 정리

보너스는 생략했고 EC2와 관련 자원의 삭제 및 재조회까지 완료했다. [정리 확인 기록](cleanup-checklist.md)
