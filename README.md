# 웹서비스설계 (2) 한국어 분반 · 13주차 Docker 실습

Docker 이미지와 컨테이너의 실행, 포트 연결, 파일 격리, 재시작·재생성, 그리고 v1에서 v2로의 변경을 확인하는 최소 Nginx 웹페이지입니다.

## 요구 사항

- Docker Desktop 또는 Docker Engine 실행 상태
- Linux 컨테이너 환경
- Dockerfile, index.html이 있는 이 디렉터리에서 실행

## 버전

- `wsd13ko:v1`: `Release v1 is online.` 문구
- `wsd13ko:v2`: `Release v2 is online.` 문구

Git 기록에서 v1 시작 파일과 v2 변경 커밋을 비교할 수 있습니다.

## 빌드와 실행

```sh
docker version
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 18381:80 wsd13ko:v1
docker ps
docker port wsd13ko-a
```

브라우저에서 <http://127.0.0.1:18381>을 엽니다. 호스트의 `18381` 포트가 컨테이너 내부 `80` 포트에 연결됩니다. 요청 로그는 다음으로 확인합니다.

```sh
docker logs wsd13ko-a
```

## 컨테이너 격리와 생명주기

```sh
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-a
docker start wsd13ko-a
docker inspect -f '{{.Id}} {{.Image}}' wsd13ko-a

docker run -d --name wsd13ko-b -p 18382:80 wsd13ko:v1
docker inspect -f '{{.Id}} {{.Image}}' wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c 'echo "created in A" > /tmp/note.txt'
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

B에서 파일을 찾지 못하는 것이 예상 결과입니다. 두 컨테이너는 같은 이미지를 바탕으로 만들어도 각자의 쓰기 계층을 가집니다. 이 실습에서는 볼륨이나 바인드 마운트를 사용하지 않습니다.

컨테이너 재시작은 같은 컨테이너를 다시 실행하므로 컨테이너 ID와 쓰기 계층의 파일이 유지됩니다. 삭제 후 새로 만들면 새 컨테이너 ID와 빈 쓰기 계층을 얻습니다.

```sh
docker restart wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
docker rm -f wsd13ko-a
docker run -d --name wsd13ko-a -p 18381:80 wsd13ko:v1
docker inspect -f '{{.Id}}' wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

새로 만든 A에서 `cat`이 실패하는 것이 예상 결과입니다.

## v1에서 v2로 변경

`index.html`의 제목 문구를 v1에서 v2로 수정한 뒤 새 이미지를 만들고 별도 컨테이너로 실행합니다.

```sh
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 18383:80 wsd13ko:v2
docker image ls wsd13ko
```

- A(v1): <http://127.0.0.1:18381>
- v2: <http://127.0.0.1:18383>

로컬 파일 수정은 이미지나 실행 중인 컨테이너 파일을 직접 바꾸지 않습니다. `docker build`가 새 이미지에 수정 내용을 복사하고, 새 이미지로 컨테이너를 실행해야 v2를 확인할 수 있습니다.

## 요청 경로 확인 예

```sh
curl -i 'http://127.0.0.1:18381/?visit=1'
curl -i 'http://127.0.0.1:18381/?visit=2'
docker logs wsd13ko-a
```

상태 코드와 로그는 캐시 등 환경에 따라 달라질 수 있으므로 실제로 관찰한 값을 기록합니다.

## 정리

필요한 출력과 캡처를 저장한 뒤 이 실습의 컨테이너와 태그만 제거합니다.

```sh
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

## Dockerfile 설명

- `FROM nginx:1.28-alpine`: Nginx가 포함된 기본 이미지를 기반으로 사용합니다.
- `COPY index.html /usr/share/nginx/html/index.html`: 빌드 컨텍스트의 웹페이지를 이미지 안의 Nginx 문서 경로에 복사합니다.

## 출처와 검증

수업 제공 Docker 실습 자료를 바탕으로 합니다. 실제 실행 결과, 브라우저 화면, Docker 버전, OS/CPU 정보는 실습 수행자가 직접 확인해 보고서에 기록해야 합니다.

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Volumes and bind mounts](https://docs.docker.com/engine/storage/)
