# AWS 서버와 AI API 실습 기록

실습일 2026-12-24~25 · 서울 리전 `ap-northeast-2`

공개 제출을 위해 AWS 계정 번호, IAM 사용자 식별값, 공인 IP는 가렸다.

## 1. AWS 계정 준비

| 항목 | 설정 및 확인 결과 |
| --- | --- |
| AWS 요금제 | 무료 플랜, 남은 크레딧 $100, 183일 |
| MFA(다중 인증) | 루트 계정에 휴대폰 인증 앱 `root-phone` 등록 |
| 실습 계정 | `practice-user` |
| 리전 | 서울 (Asia Pacific (Seoul)) |
| 예상 비용 | 1시간에 약 $0.019, 무료 크레딧 적용 시 예상 결제액 $0 |

루트 계정에는 MFA를 설정하고, 실제 서버 작업을 위해 별도의 IAM 사용자 `practice-user`를 만들었다. IAM 사용자는 필요한 권한을 부여받아 AWS에 로그인하는 작업용 계정이다.

실습 계정에 EC2 관리(`AmazonEC2FullAccess`), CloudShell 사용(`AWSCloudShellFullAccess`), CloudTrail 조회(`AWSCloudTrail_ReadOnlyAccess`) 권한을 부여. 첫 로그인 때 비밀번호를 바꾸는 권한(`IAMUserChangePassword`)도 함께 부여.

- **EC2** : AWS에서 가상 컴퓨터(서버)를 빌려 쓰는 서비스. 이번 실습에서는 웹 서버를 실행하고 AI를 호출하는 데 사용.
- **CloudShell** : AWS 콘솔에서 명령어를 입력할 수 있는 터미널. 이번 실습에서는 로그인한 계정과 AWS 자원을 확인하는 데 사용.
- **CloudTrail** : AWS에서 누가 언제 어떤 작업을 했는지 기록하는 서비스. 이번 실습에서는 EC2의 생성 및 종료 기록을 확인하는 데 사용.

**IAM 로그인 확인**

콘솔에서 `practice-user @ AWS_ACCOUNT_ID`와 서울 리전을 확인. CloudShell에서 아래 명령을 실행해 계정 번호와 사용자 ARN을 확인.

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

**주요 용어**

- **서버** : 요청을 받아 처리하고 응답하는 컴퓨터나 프로그램.
- **인스턴스** : AWS에서 생성한 가상 컴퓨터 한 대. 이번 실습에서는 EC2 인스턴스를 만든 뒤 그 안에 Nginx를 설치해 웹 서버로 사용.
- **EBS** : EC2에 연결하는 저장 공간. 노트북의 SSD처럼 운영체제, 프로그램, 파일을 저장하며 이번 실습에서는 8GiB를 사용.
- **보안 그룹** : EC2의 가상 방화벽. 어떤 IP가 어떤 포트로 접속할 수 있는지 정하며, 이번 실습에서는 내 IP에서만 SSH 22번 포트에 접속하도록 설정.
- **SSH 허용 범위** : SSH는 터미널에서 서버에 원격 접속하는 방법. 허용 범위는 접속할 수 있는 IP 주소를 정하는 설정이며, `/32`는 지정한 IP 주소 하나만 허용한다는 뜻.
- **키페어** : SSH 접속에 사용하는 공개 키와 개인 키 한 쌍. 공개 키는 서버에 등록하고 개인 키는 내 컴퓨터에 보관해 접속할 때 본인을 인증.

기본 CPU 사용량을 넘을 때 추가 크레딧 요금이 발생하지 않도록 Standard 모드를 선택.

최초 키페어 `key-061284f91bf73e0ed`의 파일을 내려받지 못해 삭제. 맥에서 새 키를 만들고 공개 키만 AWS에 등록. [오류와 해결 과정](troubleshooting.md#1-키페어-파일을-찾지-못함)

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

키 파일을 나만 읽도록 제한. 접속 후 서버의 이름과 사용자 `ubuntu`가 표시되어 접속 성공을 확인.

## 3. 웹 서버 테스트

Nginx는 웹페이지를 요청받아 제공하는 웹 서버 프로그램. EC2 안에 설치하고 간단한 HTML 페이지를 작성.

**Nginx 설치 및 실행**

```text
$ sudo apt-get update && sudo apt-get install -y nginx && sudo systemctl enable --now nginx
Setting up nginx (1.28.3-2ubuntu1.16) ...
 * Upgrading binary nginx
   ...done.
Synchronizing state of nginx.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nginx
```

**HTML 페이지 작성**

`/var/www/html/index.html`에 웹페이지 파일을 저장.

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

**웹 서버 동작 확인**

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

**결과** · `HTTP 200 OK`는 요청이 정상적으로 처리됐다는 의미. EC2 안에서 HTML 페이지에 접속해 Nginx가 정상 응답하는 것을 확인.

![HTML 페이지 미리보기](images/nginx-preview.jpg)

*EC2 종료 후 실습 당시 HTML 원문을 로컬에서 열어 캡처한 참고 화면.*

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

Groq은 결제 수단 등록 없이 무료로 AI API를 테스트할 수 있어 선택. Groq에서 실습용 API 키를 발급받음.

Groq은 일반적인 질문과 답변을 기본적으로 저장하지 않지만, 장애나 악용 조사 등의 경우 최대 30일 보관할 수 있다. [데이터 정책](https://console.groq.com/docs/your-data)

### API 키 설정 방법

API 키는 AI 서비스에 접속하기 위한 비밀번호 같은 값. EC2의 `run_once.sh` 파일에 키를 안전하게 입력하고 AI를 호출하는 과정을 작성. 실제 키 입력은 아래 Python 코드가 준비된 뒤 호출 스크립트를 실행할 때 진행.

1. 터미널에 API 키를 입력하되 화면에는 표시되지 않도록 설정.
2. 입력한 키를 `AI_API_KEY`라는 환경변수에 임시 저장.
3. Python 프로그램은 환경변수에서 키를 읽어 AI를 호출.
4. 호출을 끝낸 뒤 환경변수를 삭제.

이렇게 하면 소스 코드나 명령 기록에 키를 직접 남기지 않고 AI를 호출할 수 있다. GitHub에 키를 실수로 올릴 위험도 줄어든다.

```bash
trap 'unset AI_API_KEY' EXIT                 # 스크립트 종료 시 환경변수 자동 삭제
read -rsp 'Groq API key (hidden): ' AI_API_KEY # API 키 숨김 입력
export AI_API_KEY                            # Python에 환경변수 전달
python3 call_once.py                         # AI API 호출
unset AI_API_KEY                             # 환경변수 삭제
```

### AI 호출 코드 작성

EC2에 `~/cloud-practice/call_once.py` 파일을 만들고 보낼 질문을 작성했다.(read -rsp 'Groq API key (hidden): ' AI_API_KEY)

<details>
<summary>실제 사용한 Python 코드 (call_once.py)</summary>

```python
import json
import os
import sys
import urllib.error
import urllib.request

api_key = os.environ.get("AI_API_KEY")
if not api_key:
    sys.exit("AI_API_KEY is missing")

payload = {
    "model": "openai/gpt-oss-20b",
    "messages": [
        {"role": "user", "content": "한 문장으로 클라우드 서버를 소개해 주세요."}
    ],
    "max_completion_tokens": 256,
    "reasoning_effort": "low",
}
request = urllib.request.Request(
    "https://api.groq.com/openai/v1/chat/completions",
    data=json.dumps(payload, ensure_ascii=False).encode("utf-8"),
    headers={
        "Authorization": "Bearer " + api_key,
        "Content-Type": "application/json",
        "User-Agent": "cloud-practice/1.0",
    },
    method="POST",
)
print("[Request]", json.dumps(payload, ensure_ascii=False))
try:
    with urllib.request.urlopen(request, timeout=30) as response:
        print("[HTTP]", response.status)
        print(response.read().decode("utf-8"))
except urllib.error.HTTPError as error:
    print("[HTTP]", error.code)
    print(error.read().decode("utf-8", errors="replace").replace(api_key, "[REDACTED]"))
    sys.exit(1)
except (urllib.error.URLError, TimeoutError) as error:
    print("[Network error]", str(error).replace(api_key, "[REDACTED]"))
    sys.exit(1)
```

</details>

### AI 호출 결과

**실행 명령어**

```bash
ssh -t -i /private/tmp/emily-aws-practice-keys/practice-key.pem ubuntu@EC2_PUBLIC_IP 'bash ~/cloud-practice/run_once.sh'
```

**질문을 보내는 과정**

1. 맥 터미널에서 SSH로 EC2에 접속해 `run_once.sh`를 실행.
2. API 키를 숨김 입력해 환경변수에 저장.
3. `call_once.py`가 환경변수에서 키를 읽고, 미리 작성한 질문을 Groq API에 HTTP POST 요청으로 전송.
4. Groq에서 AI 답변이 돌아오면 HTTP 상태 코드와 응답 본문을 터미널에 출력.

**AI 응답**

Groq API의 HTTP 상태 코드 200과 답변을 확인.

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

EC2를 종료한 뒤 저장 공간, 키페어, 보안 그룹 등 실습에서 만든 자원의 삭제를 확인. CloudTrail에서 EC2의 생성 및 종료 기록도 확인. 보너스 과제는 생략. [자원 정리 및 비용 확인](cleanup-checklist.md)
