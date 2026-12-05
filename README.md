# 웹서비스설계 (2) 한국어 분반 · 13주차 Docker 실습

Nginx 정적 페이지를 Docker 이미지로 빌드하고, 컨테이너 실행·포트 연결·파일 격리·재시작·재생성·버전 변경을 확인하는 실습 저장소입니다.

## 저장소 파일

```text
.
├── .dockerignore
├── Dockerfile
├── README.md
└── index.html
```

- `Dockerfile`: `nginx:1.28-alpine`을 기반으로 사용하고 페이지 파일을 이미지에 복사합니다.
- `index.html`: 브라우저에 보이는 실습 페이지입니다.
- `.dockerignore`: 빌드 컨텍스트에서 불필요한 파일을 제외합니다.

## 준비

- Docker Desktop 또는 Docker Engine이 실행 중이어야 합니다.
- Linux 컨테이너 환경을 사용합니다.
- 터미널을 이 저장소 디렉터리에서 엽니다.
- Docker CLI가 PATH에 없으면 macOS에서는 `export PATH="$HOME/.docker/bin:$PATH"`를 실행합니다.

```sh
docker version
ls
```

`docker version`에서 Client와 Server가 모두 보여야 합니다. 프로젝트 파일은 `Dockerfile`과 `index.html`입니다.

## v1 이미지 빌드와 A 실행

```sh
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-a
docker port wsd13ko-a
```

브라우저에서 <http://127.0.0.1:18381>을 열면 `Release v1 is online.`이 보입니다. `-p 18381:80`에서 왼쪽 `18381`은 호스트 포트, 오른쪽 `80`은 컨테이너 포트입니다. `FROM nginx:1.28-alpine`은 기반 이미지를 선택하고, `COPY index.html /usr/share/nginx/html/index.html`은 빌드 컨텍스트의 페이지를 Nginx 웹 루트로 복사합니다.

## 요청, 로그, 포트 확인

```sh
curl -i 'http://127.0.0.1:18381/?visit=1'
curl -i 'http://127.0.0.1:18381/?visit=2'
docker logs wsd13ko-a
docker port wsd13ko-a
```

응답 상태 코드는 캐시와 클라이언트 조건에 따라 달라질 수 있습니다. 제출 보고서에는 이 저장소의 예상값을 복사하지 말고 본인이 실행해 관찰한 상태 코드와 로그를 적습니다.

## 컨테이너 생명주기와 파일 격리

### 중지와 시작

```sh
docker inspect --format='{{.Id}} {{.State.Status}}' wsd13ko-a
docker stop wsd13ko-a
docker inspect --format='{{.Id}} {{.State.Status}}' wsd13ko-a
docker start wsd13ko-a
docker inspect --format='{{.Id}} {{.State.Status}}' wsd13ko-a
```

중지 상태에서는 웹 요청이 실패하고, 시작 후에는 다시 접속됩니다. stop/start는 기존 컨테이너를 사용하므로 ID가 유지됩니다.

### 같은 이미지에서 만든 A와 B

```sh
docker run -d --name wsd13ko-b -p 18382:80 wsd13ko:v1
docker inspect --format='{{.Name}} container={{.Id}} image={{.Image}}' wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c 'echo "created in A" > /tmp/note.txt'
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

A와 B는 같은 이미지 ID를 공유하지만 컨테이너 ID와 쓰기 계층은 각각 다릅니다. 따라서 `/tmp/note.txt`는 A에서만 읽힙니다. 이 실습에서는 볼륨이나 바인드 마운트를 연결하지 않습니다.

### 재시작과 삭제 후 재생성

```sh
docker restart wsd13ko-a
docker inspect --format='{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt

docker rm -f wsd13ko-a
docker run -d --name wsd13ko-a -p 18381:80 wsd13ko:v1
docker inspect --format='{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

restart는 같은 컨테이너를 다시 실행해 ID와 쓰기 계층 파일을 보존합니다. 삭제 후 같은 이름으로 만든 컨테이너는 새 ID와 새 쓰기 계층을 가지므로 이전 파일이 없습니다. 이름은 컨테이너의 고유 ID가 아닙니다.

## v1에서 v2로 변경

먼저 `index.html`의 제목 문구를 `Release v1 is online.`에서 `Release v2 is online.`으로 수정합니다. 수정만 한 상태에서 A(18381)는 v1 페이지를 계속 보여야 합니다. 그 다음 새 이미지와 새 컨테이너를 만듭니다.

```sh
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 18383:80 wsd13ko:v2
docker image inspect --format='{{.RepoTags}} {{.Id}}' wsd13ko:v1 wsd13ko:v2
```

- A, v1: <http://127.0.0.1:18381> · `Release v1 is online.`
- v2 컨테이너: <http://127.0.0.1:18383> · `Release v2 is online.`

로컬 파일 수정은 이미 빌드된 이미지나 실행 중 컨테이너 내부 파일을 자동으로 바꾸지 않습니다. 변경 내용을 이미지에 담으려면 다시 빌드하고, 새 이미지로 컨테이너를 실행해야 합니다. 저장소의 Git 커밋에서 v1 초기본과 v2 문구 변경을 비교할 수 있습니다.

## 정리

필요한 명령 출력과 캡처를 저장한 뒤 이 실습의 컨테이너와 태그만 제거합니다.

```sh
docker rm -f wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

정리 명령은 실습 리소스만 대상으로 합니다. 다른 프로젝트의 컨테이너·이미지를 삭제하지 않습니다.

## 결과 기록과 참고 자료

보고서의 OS/CPU, Docker Client/Server 버전, 포트, 상태 코드, 컨테이너·이미지 ID는 **홍나린이 이 실습을 직접 수행해 확인한 값**입니다. Docker 환경과 실행에 따라 결과가 달라질 수 있으므로 다른 환경에서는 각자 관찰한 값을 기록합니다. 여기서 ‘실습 수행자’는 과제를 직접 실행한 학생, 즉 보고서 작성자 본인을 뜻합니다.

Dockerfile 설명과 포트·스토리지 개념 참고:

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Volumes and bind mounts](https://docs.docker.com/engine/storage/)
- 수업 제공 자료: `Week13_Docker_Lab_KO.html`
