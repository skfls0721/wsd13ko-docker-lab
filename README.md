# 웹서비스설계 (2) 한국어 분반 · 13주차 Docker 실습

Nginx 정적 페이지를 Docker 이미지로 빌드하고, 컨테이너 실행·포트 연결·파일 격리·재시작·재생성·버전 변경(v1 → v2)을 직접 확인한 실습 저장소입니다.

- 학번/이름: 202323035 홍나린
- 실습일: 2026-12-04 ~ 2026-12-05
- 환경: macOS Sequoia 15.7.9, Apple M3 (arm64), Docker Client/Server 29.10.1 (Docker Desktop 4.101.0)

## 저장소 파일

```text
.
├── .dockerignore
├── Dockerfile
├── README.md
└── index.html
```

- `Dockerfile`: `nginx:1.28-alpine`을 기반 이미지로 쓰고, `index.html`을 Nginx 웹 루트로 복사합니다.
- `index.html`: 브라우저에 보이는 실습 페이지입니다.
- `.dockerignore`: 모든 파일을 제외한 뒤 `Dockerfile`과 `index.html`만 빌드 컨텍스트에 포함합니다.

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

## 사용한 포트

| 컨테이너 | 이미지 | 호스트 포트 → 컨테이너 포트 |
| --- | --- | --- |
| `wsd13ko-a` (A) | `wsd13ko:v1` | 18381 → 80 |
| `wsd13ko-b` (B) | `wsd13ko:v1` | 18382 → 80 |
| `wsd13ko-v2` | `wsd13ko:v2` | 18383 → 80 |

포트 충돌은 없어 호스트 포트를 바꾸지 않았습니다.

## 준비

- Docker Desktop 또는 Docker Engine을 실행하고 Linux 컨테이너 환경을 사용합니다.
- 터미널을 이 저장소 디렉터리에서 엽니다.
- Docker CLI가 PATH에 없으면 macOS에서 `export PATH="$HOME/.docker/bin:$PATH"`를 실행합니다. 실습 초기에 `command not found: docker`가 나와 이 방법으로 해결했습니다.

```bash
docker version
ls
```

`docker version`에서 Client와 Server가 모두 보여야 하고, 현재 폴더에 `Dockerfile`과 `index.html`이 있어야 합니다.

## 1. v1 이미지 빌드와 A 실행

```bash
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-a
docker port wsd13ko-a
```

브라우저에서 <http://127.0.0.1:18381>을 열면 `Release v1 is online.`이 보입니다. `-p 18381:80`에서 18381은 호스트 포트, 80은 컨테이너 포트입니다. `FROM`은 기반 이미지를 고르고, `COPY`는 빌드 시 로컬 페이지를 이미지 안의 Nginx 웹 루트로 복사합니다.

## 2. 요청, 로그, 포트 확인

```bash
curl -sS -o /dev/null -w '?visit=1 HTTP %{http_code}\n' 'http://127.0.0.1:18381/?visit=1'
curl -sS -o /dev/null -w '?visit=2 HTTP %{http_code}\n' 'http://127.0.0.1:18381/?visit=2'
docker logs --tail 12 wsd13ko-a
docker port wsd13ko-a
```

상태 코드는 캐시와 클라이언트 조건에 따라 달라질 수 있어 실제 관찰한 결과를 기록했습니다. 이번 실행에서는 두 요청 모두 200이었고 304는 없었습니다. `docker port`는 `80/tcp -> 0.0.0.0:18381`과 `[::]:18381`을 보여 줬습니다. 브라우저가 별도로 요청하는 `/favicon.ico`는 파일이 없어 404가 나올 수 있으며 `?visit` 요청과는 별개입니다.

## 3. 컨테이너 생명주기와 파일 격리

### 중지와 시작

```bash
docker inspect --format='{{.Id}} {{.State.Status}}' wsd13ko-a
docker stop wsd13ko-a
docker inspect --format='{{.Id}} {{.State.Status}}' wsd13ko-a
curl --max-time 2 -sS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:18381/
docker start wsd13ko-a
docker inspect --format='{{.Id}} {{.State.Status}}' wsd13ko-a
curl -sS -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:18381/
```

중지 중에는 연결이 실패해 curl에 `HTTP 000`이 나오고, 시작 후에는 `HTTP 200`으로 접속됐습니다. stop/start는 기존 컨테이너를 사용하므로 ID가 유지됩니다.

### 같은 이미지에서 만든 A와 B

```bash
docker run -d --name wsd13ko-b -p 18382:80 wsd13ko:v1
docker inspect --format='{{.Name}} container={{.Id}} image={{.Image}}' wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c 'echo "created in A" > /tmp/note.txt'
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

A와 B는 같은 이미지 ID를 공유하지만 컨테이너 ID와 쓰기 계층은 서로 다릅니다. `/tmp/note.txt`는 A에서 읽혔고 B에서는 `No such file or directory`가 나왔습니다. 이 실습에서는 볼륨이나 바인드 마운트를 연결하지 않았습니다.

### 재시작과 삭제 후 재생성

```bash
docker restart wsd13ko-a
docker inspect --format='{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt

docker rm -f wsd13ko-a
docker run -d --name wsd13ko-a -p 18381:80 wsd13ko:v1
docker inspect --format='{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

`restart`는 같은 컨테이너를 다시 실행하므로 ID와 쓰기 계층의 파일이 남습니다. 삭제 후 같은 이름으로 만든 컨테이너는 새 ID와 새 쓰기 계층을 가지므로 이전 파일이 없습니다. 이름은 컨테이너의 고유 ID가 아닙니다.

## 4. v1에서 v2로 변경

먼저 `index.html`의 제목을 `Release v1 is online.`에서 `Release v2 is online.`으로 수정했습니다. 파일만 수정한 상태에서 A(18381)는 v1 페이지를 계속 보여 줬습니다. 이후 새 이미지를 빌드하고 새 컨테이너를 실행했습니다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 18383:80 wsd13ko:v2
docker image inspect --format='{{.RepoTags}} {{.Id}}' wsd13ko:v1 wsd13ko:v2
```

| 대상 | 주소 | 표시 문구 |
| --- | --- | --- |
| A (v1) | <http://127.0.0.1:18381> | `Release v1 is online.` |
| v2 컨테이너 | <http://127.0.0.1:18383> | `Release v2 is online.` |

- 로컬 파일 수정, 이미지 빌드, 컨테이너 실행은 서로 다른 단계입니다.
- 파일을 고쳐도 이미 빌드된 이미지나 실행 중인 컨테이너의 파일은 자동으로 바뀌지 않습니다.
- 변경 내용을 반영하려면 다시 빌드하고 새 이미지로 컨테이너를 실행해야 합니다.
- v2 컨테이너 ID는 `c8f0a8652e77570f0782cbfd4e1e785471c8cbed75b9c85687a258dab1427dc6`입니다. 원본 터미널 캡처를 확대해 64자 전체를 대조했습니다.

### v1 → v2 변경 기록

| 커밋 | 내용 |
| --- | --- |
| `8c113fa` | Add Docker lab v1 starter (v1 초기 파일) |
| `e502179` | Update page title to release v2 (제목 문구를 v2로 변경) |

`git log --oneline`과 `git diff 8c113fa e502179`로 두 버전의 변경을 확인할 수 있습니다.

## 5. 정리

필요한 명령 출력과 캡처를 저장한 뒤 이 실습의 컨테이너와 이미지 태그만 제거했습니다.

```bash
docker rm -f wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
docker image ls nginx
```

정리 명령의 삭제 대상은 이 실습의 컨테이너 3개와 이미지 태그 `wsd13ko:v1`, `wsd13ko:v2`뿐입니다. 정리 후 컨테이너 및 `wsd13ko` 이미지 목록은 헤더만 표시됐고, `nginx` 이미지 목록도 비어 있었습니다. nginx 이미지가 목록에 보이지 않은 원인은 확인하지 못해 추측하지 않았습니다. 빌드 캐시 약 91.76 MB가 reclaimable 상태로 남았습니다. 로컬의 `Dockerfile`, `.dockerignore`, `index.html`, `README.md`는 그대로 남아 있습니다.

## 결과 기록과 참고 자료

- Docker Client/Server 버전, 포트, 상태 코드, 컨테이너·이미지 ID는 직접 실습하며 확인한 값을 보고서 PDF에 기록했습니다. 실행 환경에 따라 결과가 달라질 수 있으니, 이 저장소를 따라 해 볼 때는 본인의 실행 결과를 확인하세요.
- 브라우저 화면은 먼저 캡처한 뒤 터미널에서 실습 명령을 다시 실행해 명령 출력 증거를 추가로 기록했습니다. 터미널 캡처의 A는 삭제 후 재생성된 컨테이너라 브라우저 캡처와 시각 및 ID가 다릅니다.
- AI는 실습 명령 구성, 결과 해석, 문서 초안 정리에 사용했고, 명령 실행과 결과 확인은 직접 했습니다.

참고 자료:

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Storage: volumes and bind mounts](https://docs.docker.com/engine/storage/)
- 수업 제공 자료: `Week13_Docker_Lab_KO.html`
