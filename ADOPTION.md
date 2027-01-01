# Adoption note

## 로컬 적용 동기화 (2027-01-01)

- 복잡한 PDF 레이아웃·표·수식 추출 (mineru-doc-parse 스킬, basic/flash kit parse만, 텔레메트리 OFF·모델 local·--remote/Doclib/VLM 차단, 런처 전용). 한국어 스캔 OCR 미입증. 검색·인용은 pdfctx, HWP는 kordoc 담당.
- 이 저장소는 로컬에서 실제로 쓰는 부분만 남긴 트림 포크이며 LICENSE·출처를 유지한다. 상세 설명은 README 맨 위 참조.
- 사용 라우팅 정본(로컬): usage-routing.md. 모든 챗에서 최신 적용본(핀·런처·스킬)을 쓰며, 로컬 변경은 같은 회차에 이 포크에 반영한다 (2027-01-01 사용자 지시).
- 2027-01-01 라우팅 검토·보안점검(보드 Conditional) 반영: 런처 egress 차단·키 스크럽·금지 명령 차단 유지 확인, 스킬 설명에 설치 유도 문구 없음 확인.
