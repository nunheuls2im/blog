---
publish: true
title: Security Portfolio
created: 2026-11-07T05:59:58.574Z
modified: 2026-11-07T08:08:59.869Z
---

<div style="background-color:#161618;padding:15px;border-radius:8px;"><img src="https://contribkit.app/user/nunheuls2im.svg?palette=github&background=transparent" alt="GitHub Contributions" style="width:100%;"></div>
<div style="height: 30px;"></div>

# Welcome to My Security Portfolio

**Offensive Security | Penetration Testing | Vulnerability Assessment**

네트워크 및 시스템 인프라, 인프라 보안에 대한 이해를 바탕으로 모의해킹과 취약점 진단 역량을 쌓고 있습니다.

Web Application, Linux, Windows, AWS Cloud, Container, API 등 다양한 환경에서 취약점 분석 및 침투 테스트를 수행하고 있으며 공격 재현, 위험도 평가, 조치 방안 수립 및 진단 보고서 작성을 진행하며 기록중입니다.

단순히 취약점을 발견하고 공격을 재현하는 것에 그치지 않고 취약점의 발생 원인과 시스템에 미치는 영향을 분석하며 공격자와 방어자 양측의 관점에서 보안 개선 방안을 고민하고 있습니다.

---

## Project 01.

### 블랙박스 모의해킹 테스트

#### 주요 기술

`Penetration Testing` `Black Box` `Nmap` `Burp Suite` `Web Security` `Linux` `Windows` `Privilege Escalation` `CVSS v4.0`

#### 프로젝트 소개

실제 모의해킹 업무를 가정하여 사전 시스템 구성 정보 및 자격증명이 제공되지 않은 DMZ 네트워크 환경에서 블랙박스 모의해킹을 수행하였습니다.

- 네트워크 대역 내 활성 호스트 및 서비스 식별
- Web Application, Linux, Windows, Database, Container 환경의 취약점 분석
- 공개 CVE 및 시스템 설정에 따른 보안 취약점 검증
- 개별 취약점의 연계 가능성 및 보안 영향 분석
- CVE, CWE 기반 취약점 분류 및 CVSS 기반 위험도 평가
- 공격 재현 절차와 증적 자료를 포함한 모의해킹 보고서 작성
- 취약점별 기술적·관리적 조치 방안 수립

#### 프로젝트 성과

- 48시간 이내 상세 진단 대상 3대에 대한 침투 테스트 수행
- 총 16개의 보안 취약점 식별
  - Critical : 2건
  - High : 4건
  - Medium : 10건
- 공개 CVE 취약점 2건 및 자체 분석 취약점 14건 식별
- 취약점 연계 공격 3건 검증
- Linux 시스템 2대의 root 권한 획득
- Windows 시스템 1대의 Administrator 권한 획득
- 100페이지 이상의 블랙박스 모의해킹 보고서 작성

---

## Project 02.

### AWS 기반 클라우드 인프라 구축 및 자동화 취약점 진단

#### 주요 기술

`AWS` `VPC` `EC2` `IAM` `Security Groups` `NACL` `Auto Scaling` `RDS` `Docker` `Burp Suite` `Nmap`

#### 프로젝트 소개

AWS 기반 클라우드 환경을 구축하고 주요정보통신기반시설 기술적 취약점 분석·평가 방법 상세가이드를 기준으로 Web, Unix, AWS Cloud 환경에 대한 취약점 진단을 수행하였습니다.

- Docker Container 기반 EC2 인프라 구성
- 주요정보통신기반시설 기술적 취약점 분석·평가 방법 상세가이드 기반 점검
- AI를 활용한 자동화 취약점 진단 및 수동 교차 검증
- Docker Image 배포를 통한 팀원 간 진단 환경 표준화
- 취약점 판단 근거 및 영향도 분석
- 증적 자료와 조치 방안을 포함한 취약점 진단 보고서 작성
- 팀장으로서 업무 분배, 정기 회의 운영 및 프로젝트 일정 관리

#### 프로젝트 성과

- 총 107개 보안 항목 점검 및 28개 취약 항목 식별
  - Web Application : 16건
  - Unix : 7건
  - AWS Cloud : 5건
- 컨테이너 기반 진단 환경 표준화
- Web 및 Unix 환경에서 AWS Cloud까지 진단 범위 확장
- 취약점별 영향도 분석 및 조치 방안 수립

---

## Project 03.

### 고가용성 보안 인프라 구축 프로젝트

#### 주요 기술

`pfSense` `CARP` `HAProxy` `Suricata` `Wazuh` `MariaDB` `ModSecurity` `OWASP CRS` `Docker` `VMware`

#### 프로젝트 소개

서비스의 연속성과 보안성을 고려한 고가용성 인프라를 설계하고 네트워크 및 시스템 보안 솔루션을 구축하였습니다.

- WEB, WAS, DB 기반 서비스 아키텍처 설계 및 구축
- pfSense 이중화 및 CARP 기반 고가용성 네트워크 구성
- HAProxy를 이용한 웹 서버 부하 분산
- ModSecurity 및 OWASP CRS 기반 WAF 구축
- Suricata IDS/IPS 기반 네트워크 보안 정책 적용
- Wazuh 기반 중앙집중형 보안 모니터링 환경 구축
- Docker Container 기반 서비스 실행 환경 표준화
- 장애 전환 및 접근 제어 정책 검증

#### 프로젝트 성과

- 장애 발생 시 자동 장애 전환을 통한 서비스 연속성 검증
- Wazuh 기반 SIEM 구축 및 외부 공격 탐지 검증
- 네트워크 및 시스템 보안 정책의 동작 검증
- 서버별 실행 환경 표준화 및 서비스 동작 일관성 확보

---

## Penetration Testing Labs.

다양한 시스템과 애플리케이션을 대상으로 개인 모의해킹 실습을 진행하며 취약점 분석과 침투 테스트 과정을 문서화하고 있습니다.

#### 주요 실습 분야

- Web Application Security
- Linux & Windows Privilege Escalation
- API Security
- Active Directory
- Database Security
- Container Security
- Authentication & Access Control
- Public CVE & PoC Analysis

---

## Skills.

#### Offensive Security

`Penetration Testing` `Web Security` `Vulnerability Assessment` `Privilege Escalation` `Hash Cracking` `CVE Analysis` `CVSS v4.0`

#### Network & System

`TCP/IP` `Packet Analysis` `Linux` `Windows` `Active Directory Basics`

#### Infrastructure & Defensive Security

`Firewall` `WAF` `IDS/IPS` `SIEM` `High Availability` `Load Balancing` `Docker` `AWS Security`

---

## Experience.

### K-Digital Training 정보보안 과정 학습 튜터

- Linux 및 네트워크 기반 보안 인프라 교육 지원
- 네트워크 토폴로지 설계 및 인프라 구성 관련 기술 자문
- 네트워크 및 보안 장비의 배치 위치와 구성 방식에 대한 기술 지원
- 교육생의 실습 환경 구성 및 기술적 문제 해결 지원
- 네트워크, 시스템 및 인프라 보안 관련 질의응답
- 학습에 어려움을 겪는 교육생 대상 추가 이론 학습 지원
- 교육생의 지속적인 보안 학습을 위한 CTF 문제 직접 설계 및 제작

---

## Education

### ESTsoft 주관 K-Digital Training 정보보안 교육과정

**기간 :** 2026.01.27 ~ 2026.06.17

#### 주요 교육 내용

- 네트워크 통신 원리 및 프로토콜 분석
- Linux 및 Windows 시스템 운영
- 네트워크 및 시스템 인프라 구축
- 가상화 및 컨테이너 기반 인프라 구축
- 고가용성 보안 인프라 설계 및 구축
- Firewall, WAF, IDS/IPS 기반 보안 정책 구성
- SIEM 기반 보안 모니터링 및 공격 탐지
- 웹 애플리케이션 취약점 분석
- AWS Cloud 인프라 구축 및 클라우드 보안
- 취약점 영향도 분석 및 진단 보고서 작성

#### 성과

- 총 3회 팀 프로젝트 수행
- 2차, 3차 팀 프로젝트 팀장 역할 수행
- 정보보안 교육과정 개근 및 우수 교육생 수료
- 교육과정 수료 이후 후속 기수 학습 튜터로 채용

---

## License

`Linux Master 2급`

---

## 활동

#### DEADFACE CTF 2026 - 61st of 1758

![[Template/Image/deadface-ctf-2026-competitor.png|150]]![[Template/Image/Pasted image 20261108154953.png]]
[Credential](https://credforge.app/credentials/55819bd3-5244-4314-9539-818eac008fe6)

---

#### Contact

<div style="display: grid; grid-template-columns: 50px 8px auto; gap: 3px; align-items: center;">
  <span>Email</span><span>:</span><span>nunheuls2im@gmail.com</span>
</div>
<div style="display:grid;grid-template-columns:50px 8px max-content;column-gap:3px;row-gap:6px;align-items:center;max-width:100%;overflow-x:auto;"><span>GitHub</span><span>:</span><a href="https://github.com/nunheuls2im" target="_blank" rel="noopener noreferrer">https://github.com/nunheuls2im</a></div>
