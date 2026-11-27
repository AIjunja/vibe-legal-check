# 외부 업체와 국외이전

업체별로 기능/제품·플랜 → 전달 항목 → 목적 → 보관/처리/조회 지역 → 하위 업체 → 보유·삭제/접근 → 실제 계약·설정의 순서로 기록한다. 가입·업로드 외에도 CDN/함수의 로그·오류 수집, 인증 메일, 결제, 고객지원, 백업·복제, 원격 조회와 해외 하위 업체를 확인한다.

- **위탁과 제3자 제공**을 실제 목적 및 계약에 따라 구분한다. 운영자를 대신해 처리하는 범위와 업체가 독자 목적으로 이용하는 범위를 각각 확인한다. [개인정보 보호법](https://www.law.go.kr/법령/개인정보보호법) 제17·18조(제공·목적 외 처리)와 제26조(위탁 문서, 공개, 관리·감독, 해당 시 재위탁·홍보 관련 요건)를 대조한다. 업체의 일반 약관은 개별 서비스 운영자의 계약이나 이행에 대한 증거가 필요한 항목을 대신할 수 없다.
- **국외이전**은 해외 제공(조회 포함)·위탁·보관 여부와 적법 근거를 [제28조의8](https://www.law.go.kr/lsLinkCommonInfo.do?lsJoLnkSeq=1029332483) 및 시행령에서 확인한다. 별도 동의 등 근거별 요건을 읽는다. 계약 체결·이행 관련 근거는 처리위탁·보관의 필요성 및 법정 사항 공개 또는 법정 방법에 따른 통지의 조건을 확인한다. 공개·통지·동의 중 어떤 요건이 실제 근거에서 필요한지, 이전 항목·국가·시기·방법·수령자·목적·기간·거부 관련 기재, 보호조치를 각각 확인한다. 국내 DB 리전만으로 로그·인증·백업·지원 접근 또는 하위 업체까지 국내라고 볼 수 없다.
- 플랜이나 설정이 다른 제품의 조항을 가져오지 않는다. 계약·설정은 비밀값 없는 요약 또는 공개 제조사 문서로 확인한다. 제공사의 기본값, 데이터 학습 이용, 서버 소재지, 재위탁사는 사용자 프로젝트에서 확인하기 전까지 확정하지 않는다.

| 업체 | 실제 확인할 항목과 공식 자료 |
| --- | --- |
| Vercel | CDN·Functions/Edge·로그·분석·지원 및 하위 처리자. [DPA](https://vercel.com/legal/dpa) · [함수 리전](https://vercel.com/docs/functions/configuring-functions/region) |
| Supabase | 프로젝트 DB, Auth, Storage, Functions, 백업·지원·하위 처리자의 실제 위치와 범위. [데이터 위치 FAQ](https://supabase.com/legal/privacy-resources/data-residency-and-transfers-faq) · [DPA](https://supabase.com/legal/customer-resources/data-processing-addendum) |
| Gemini | Gemini API·AI Studio와 Vertex AI를 구분한다. 과금 상태/티어, 프롬프트·파일·응답, 서비스 개선 이용, 안전 로그, 사용 지역과 처리 조건을 확인한다. [Gemini API 추가 약관](https://ai.google.dev/gemini-api/terms) · [Vertex AI 생성형 AI 데이터 거버넌스](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance) |
