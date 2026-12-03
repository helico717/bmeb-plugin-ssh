> **한국어 번역본** (원본 문서: [README.zh.md](README.zh.md))

# BetterMEB SSH 플러그인

BetterMEB용 독립 SSH 서비스 플러그인으로, 차량 인포테인먼트에 이미 포함된 OpenSSH를 사용하여 IPv4 TCP `2223` 포트에서 별도 인스턴스를 실행합니다.

저장소 이름은 `bmeb-plugin-ssh`이며, BetterMEB 플러그인 ID는 `sshd`, 버전은 `0.2.0`으로 유지됩니다.

## 설치

이미 설치된 [BetterMEB](https://github.com/vw-id-headunit-lab/bettermeb)와 Linux `/proc`, `/bin/sh`, `sshd`, `ssh-keygen`, `iptables` 및 스크립트에서 사용하는 일반 shell 도구가 필요합니다. root 권한으로 실행되며 시스템에 미리 준비된 OpenSSH 실행 환경에 의존합니다.

이 저장소의 `manifest.json`, `run.sh`, `cleanup.sh`를 차량 인포테인먼트에 복사합니다:

```text
/lge/app_rw/bettermeb/plugins/sshd/
├── manifest.json
├── run.sh
└── cleanup.sh
```

두 스크립트에 실행 권한을 부여합니다:

```sh
chmod 755 /lge/app_rw/bettermeb/plugins/sshd/run.sh \
  /lge/app_rw/bettermeb/plugins/sshd/cleanup.sh
```

플러그인은 BetterMEB가 로드합니다. manifest는 기본적으로 활성화 및 자동 시작으로 설정되어 있으며, BetterMEB가 정상 모드에 진입하고 HMI가 안정화된 뒤 플러그인을 시작합니다. 플러그인에는 사용자 설정 화면이 없으며 포트는 `2223`으로 고정되어 있습니다.

접속 방법:

```sh
ssh -p 2223 root@<设备IPv4地址>
```

## 인증 및 영구 데이터

- 최초 실행 시 `PLUGIN_DATA_DIR/ssh_host_ed25519_key`에 호스트 개인키를 생성하고 이후 실행에서 재사용합니다.
- 공개키 인가 파일은 `PLUGIN_DATA_DIR/authorized_keys`이며 최초 생성 시 비어 있습니다. 기존 관리 채널을 통해 본인 클라이언트 공개키를 추가하고 권한을 `600`으로 유지하세요.
- 현재 매개변수는 root, 공개키, 비밀번호 및 빈 비밀번호 인증을 허용합니다(`AuthenticationMethods=any`). **기기의 root 계정이 빈 비밀번호를 허용하는 경우, 네트워크로 도달 가능한 클라이언트가 비밀번호 없이 로그인할 수 있습니다.** 실제 기기 계정 상태와 네트워크 환경에 맞추어 배포하세요.
- 플러그인은 root 계정이나 비밀번호를 수정하지 않으며, 시스템 SSH의 호스트 키나 인가 파일을 가져오지도 않습니다.
- 저장소에는 어떠한 기기 키, 인가 공개키 또는 실행 데이터도 포함되어 있지 않습니다.

## 생명주기

실행 진입점은 `run.sh`, 정리 진입점은 `cleanup.sh`입니다. BetterMEB는 다음 환경 변수를 주입합니다:

| 환경 변수 | 용도 |
| --- | --- |
| `PLUGIN_DIR` | 플러그인 스크립트가 위치한 디렉터리 |
| `PLUGIN_DATA_DIR` | 호스트 키와 인가 파일을 영구 저장 |
| `PLUGIN_TMP_DIR` | 임시 `ready` 및 `cleanup.status` 회신 파일 |
| `PLUGIN_GENERATION` | 준비 회신에 기록하는 시작 세대 번호(미제공 시 `0`) |

플러그인은 `sshd` 매개변수를 검증하고 `bettermeb-sshd-2223` 주석이 달린 IPv4 `INPUT` 허용 규칙을 멱등적으로 추가한 뒤 `sshd`를 시작합니다. 이번 자식 프로세스가 실제로 `2223` 수신 소켓을 점유한 것을 확인한 후에야 준비 완료를 보고합니다. 포트 충돌 시 시작에 실패하며 다른 수신 인스턴스를 인수하지 않습니다.

중지 시 자신의 자식 프로세스를 종료하고 자신의 방화벽 규칙을 제거하며, 영구 데이터는 보존합니다. 비정상 종료 시 최대 2회 자동 재시도하며 백오프는 각각 2초, 5초입니다. 시스템 기존 SSH 서비스는 이 플러그인이 관리하지 않습니다.

## 알려진 로그 안내

이번 독립 추출은 업스트림 플러그인 동작을 그대로 유지합니다:

- `Unsupported option UsePAM`: 스크립트가 명시적으로 `UsePAM=no`를 전달하므로 PAM 지원 없이 컴파일된 OpenSSH는 이 메시지를 출력합니다. 보통 시작을 막지 않으며, 시작 검증·정식 시작·연결 시 매개변수를 다시 파싱하면서 반복 출력될 수 있습니다.
- `iptables: Bad rule (does a matching rule exist in that chain?)`: 시작과 정리 시 `iptables -C`로 규칙을 조회할 때 규칙이 없으면 stderr 출력이 발생하며, 스크립트는 반환 코드 `1`을 정상적인 "존재하지 않음" 분기로 처리합니다. 정리 시 규칙 삭제에 성공한 뒤 재확인할 때도 한 번 나타날 수 있습니다.
- 새 SSH 연결 자체는 이 플러그인의 방화벽 스크립트를 호출하지 않습니다. UI에 로그가 중복 표시된다면 플러그인 PID, generation 및 실시간 로그 연결이 캐시를 재생했는지 함께 확인해야 합니다.

## 검증

Linux에 Go 1.22 이상 및 `ssh-keygen`을 설치한 뒤 실행:

```sh
sh -n run.sh cleanup.sh
go test -v ./...
```

테스트는 가짜 `sshd`/`iptables` 자식 프로세스를 사용하여 시작, 준비 완료, 중지 정리, 키 재사용, 인가 파일 보존, 포트 충돌 및 방화벽 조회 예외를 검증하며, 호스트 방화벽이나 SSH 서비스를 변경하지 않습니다. 테스트는 일시적으로 로컬 루프백 주소의 `2223` 포트를 점유하며, 포트가 이미 사용 중이면 생명주기 테스트를 건너뜁니다.

## 출처

[BetterMEB](https://github.com/vw-id-headunit-lab/bettermeb) 커밋 `aba6659fc425572d26e701426b30ac3de6928a19`의 `deploy/plugins/sshd/`에서 추출했으며, 생명주기 테스트는 `deploy/sshd_test.go`에서 가져와 테스트 패키지명과 플러그인 디렉터리 경로만 조정했습니다.
