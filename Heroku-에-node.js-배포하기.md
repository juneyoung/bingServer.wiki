Heroku 에 node.js 배포하기

Steps - Heroku 콘솔(Web UI)
1. App 을 만듭니다.
2. App 을 눌러 상세에 진입 후, `Deploy` 탭에서 git 리파지토리를 연동합니다.
3. Code base 새팅이 완료된 후 `DelployBranch` 버튼을 사용하여 배포할 수 있습니다.

Steps - Code base 
1. `package.json` 에 `engines` 라는 키값을 부여합니다. 안에는 `node` 나 `npm`, `yarn` 과 같은 프로그램과 버전을 명시합니다.
2. `vim Procfile` 이라고 해서 Procfile 을 작성합니다. 네임스페이스와 명령어로 구성되어 있습니다.
3. `sever.js` 같이 서버를 기동하는 스크립트에서 `port` 항목을 `let port = process.env.PORT || 사용하고 싶은 포트` 로 바꿔줍니다.
4. `git` 에 반영 후 Heroku 콘솔에서 `App > Deploy > DeployBranch` 를 실행합니다.

명령어들 
```
# 로그 조회 
# 0. 실시간
$> heroku logs --tail --app ${앱이름} 
# 1. 지난 200 줄 조회
$> heroku logs -n 200 --app ${앱이름}

# 로컬 환경 실행. 배포실패 시 디버깅용으로 좋음
# web 은 Procfile 에 명시된 네임스페이스입니다.
$> heroku local web
```

주의사항
npm start 에 `$PORT=사용하고 싶은 포트` 를 명시하면 오류가 발생합니다. Heroku 가 임의로 포트를 제공하고 해당 포트를 80에 맵핑합니다. `process.env.PORT` 라고 PORT 시스템 변수를 사용자가 넘기면 절대 안됨.