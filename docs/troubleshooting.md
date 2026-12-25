# 실습 중 문제와 해결 방법

## 1. 키페어 파일을 찾지 못함

**문제** · EC2에 접속하는 데 필요한 PEM 파일이 다운로드되지 않았다.

```text
Download event not confirmed
```

**해결** · AWS의 기존 키페어를 삭제. 맥에서 새 키를 만든 뒤 공개 키를 AWS에 등록.

```text
~ $ aws ec2 delete-key-pair --key-pair-id key-061284f91bf73e0ed --region ap-northeast-2
{
    "Return": true,
    "KeyPairId": "key-061284f91bf73e0ed"
}
```

**결과** · 새 키페어 `key-08bf2dac59bdd9ca7`로 SSH 접속에 성공했다.
