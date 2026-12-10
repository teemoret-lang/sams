SAMS Mobile 1.9.6 — GitHub Actions 빌드 프로젝트
ZIP을 풀고 SAMS_Mobile 폴더 안의 모든 항목(.github 포함)을 GitHub 비공개 저장소의 루트에 업로드합니다. Actions > Build SAMS APK > Run workflow를 실행합니다. 성공 후 Artifacts > SAMS-APK를 다운로드하고 압축을 풀어 app-debug.apk를 설치합니다.
테스트용 debug APK입니다. GitHub 실행마다 서명 키가 달라질 수 있으므로 이후 업데이트 전에 고정 서명 키를 설정해야 합니다. 기존 HTML 데이터는 자동 이전되지 않습니다. NFC 및 실제 서버 로그인은 미구현입니다. CSV 내보내기는 Android WebView에서 별도 구현이 필요할 수 있습니다. 실제 학생 데이터는 저장소에 올리지 마세요.
