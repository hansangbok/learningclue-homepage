# 러닝클루 홈페이지

- 공개: GitHub Pages (저장소 hansangbok/learningclue-homepage, main) → https://www.learningclue.co.kr (11/30 연결, 옛 github.io 주소는 자동으로 넘어감)
- 도메인: 가비아 등록 · 가비아 네임서버(ns.gabia.co.kr 등)에서 DNS 관리. 메일 MX · SPF는 다우오피스. 11/30 전 기록은 문서 폴더 04 `2026-11-30_도메인_DNS기록_백업.md`
- 관리: Claude가 파일을 고쳐 올림. 대표님은 문구 · 사진 · 숫자만 알려 주시면 됨
- 마케팅 활용 방안: `../[문서] 자동화시스템 개발기록/04_플랫폼화 기획/2026-11-30_홈페이지_마케팅활용방안_v1.md`

## 사이트 구성

| 주소 | 파일 | 내용 |
|---|---|---|
| / | index.html | 첫 화면(비전 · 숫자) → 사명 → 하는 일 → 운영 절차 6단계 → 수준 체계 → 수행 사례 → 강사진 · 강사 지원 · 추천 → 교육 문의 |
| /courses.html | courses.html · courses.js · data/courses.json | 교육 과목 찾기(분야 · 수준 · 검색) · 학습 가이드 |
| /privacy.html | privacy.html | 개인정보처리방침 (시행 2026-12-01) |
| /lifecare/ | lifecare/index.html | 부산대 라이프케어 과정 모집 페이지 — **아직 안 올림** (신청 폼 주소 · 마감일 정해지면) |
| /assets/ | 로고 · favicon · og.png · 회사소개서 PDF | |
| /robots.txt · /sitemap.xml | | 검색 등록용 (주소는 도메인 기준) |

디자인: tokens.css(색 · 글자 · 간격) + style.css 하나. 공통 색은 하늘빛 · 크림 · 코랄.

## 다른 시스템과 이어진 곳

- 강사 지원 · 추천 버튼 → 교육운영 웹앱 고정 배포 `…/exec?page=apply` (추천은 `&from=rec`)
- 교육 문의 폼 → 교육운영 웹앱 doPost(action: inquiry) → 강사풀 책 「교육문의」 시트 + 접수 확인 메일 + 대표 메일로 답장 초안 + RFP 목록
- 문의 폼은 **알게 된 경로**(고객 선택)와 **들어온 링크**(주소 끝 `?from=이름`, utm, 다른 사이트)를 「유입경로」 칸에 함께 남김
- 과목 목록 data/courses.json은 문의 답장 초안에서도 읽음 → 도메인 바꾸면 교육운영 `EO_INQ.COURSES_URL`도 바꿀 것

## 공개 저장소에 안 올리는 것 (.gitignore)

- lifecare/promo/ (포스터 · 카드뉴스 · 현수막 시안), lifecare/행정/ (과업지시서 생성 스크립트)
- 작업 메모(.md) — README만 올림

## 도메인 연결하는 날

1. 저장소에 `CNAME` 파일(www.learningclue.co.kr) 추가, GitHub Pages 설정에서 도메인 · HTTPS 켜기
2. 호스트코코아 DNS: www → `hansangbok.github.io` (CNAME), 루트 도메인 → GitHub Pages IP 4개(A 레코드)
3. 주소 바꾸기: 세 페이지의 og:url · og:image, 교육운영 `EO_INQ.COURSES_URL`
4. 네이버 서치어드바이저 · 구글 서치 콘솔에 사이트 등록 → sitemap.xml 제출 (소유 확인 코드는 Claude가 넣음)
5. 아임웹 해지

## 고칠 때 순서

파일 수정 → 미리보기(launch.json "homepage", 포트 5180) 확인 → 대표님 확인 → 커밋 · 올림
