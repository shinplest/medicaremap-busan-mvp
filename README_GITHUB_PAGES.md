# 메디케어맵 부산 — GitHub Pages 배포 절차 (Iteration 18)

## 포함 파일
- `index.html`: 정적 제출용 대시보드
- `risk_scores_dongnae_hourly.csv`: 13개 행정동 × 24시간 위험점수 312행
- `pharmacies_real.json`: 공공심야약국 좌표 기반 12행
- `mvp_independent_validation_iteration18.json`: 독립 검증 파일

## 배포 절차
1. 새 GitHub repository 생성
2. 위 4개 파일을 repository root에 업로드
3. Settings → Pages → Deploy from branch → main/root 선택
4. 발급 URL을 휴대폰 LTE/타 네트워크에서 접속
5. 외부 접속 캡처 4종과 공개 URL QR을 재생성

주의: 이 파일은 배포 준비 패키지이며, 현재 cron 환경에서 공개 URL을 허위로 생성하지 않았습니다.
