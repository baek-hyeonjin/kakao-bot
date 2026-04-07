# Kakao OpenChat Bot

Android Accessibility Service를 활용한
카카오 오픈채팅방 실시간 운영 자동화 앱

## 기술 스택
- Kotlin
- Android Accessibility Service
- SharedPreferences
- Discord API (연동 예정)

## 주요 기능
- 입장 감지 및 자동 환영 메시지 전송
- 퇴장 감지 및 본방/구인방 교차 알림
- 내전 요청 명령어 파싱 및 운영진 채널 자동 전달
- 멤버 현황 비교 및 이탈자 감지

## 핵심 포인트
카카오톡 공식 API 없는 환경에서
Accessibility Service로 우회 구현
실제 900명 규모 커뮤니티 적용 운영
