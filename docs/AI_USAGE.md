# AI 활용 상세

## 1.


## 2. 상대방측에서 docker compose 로 실행 시 현재 내가 작성한 docker-compose.yml 파일이 어떠한 문제를 발생시키는지.
- 제가 사용했던 Bind Mount 는 실수로 git에 커밋되거나, Windows ↔ Linux 권한 문제 가끔 발생하여 Named volume 방식을 추천받음.
- 프로젝트 전체를 컨테이너에서 실행하려면 아래의 파일들을 이미지에 삽입.
    - node_modules 전체 (수백 MB) 
    - .next/ 폴더, 
    - package.json
    하지만 next.config.ts 에 아래의 코드를 삽입함으로 yarn build 시 .next/standalone/ 폴더가 생성되는데, 여기에 실행에 꼭 필요한 의존성만 자동으로 추려서 담아줌. 
    이미지 크기가 100~200MB로 줄어들며 채점자가 받는 이미지 빌드 시간도 짧아지고, 디스크도 덜 먹음.
    ```
        const nextConfig = {
        output: 'standalone',
        };
    ```