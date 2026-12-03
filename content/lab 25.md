---
publish: true
title: 모의해킹 보고서 – lab 25
created: 2026-12-03T05:30:55.535Z
modified: 2026-12-03T12:02:06.737Z
---

<div style="height: 30px;"></div>

# 목차

<div style="height: 30px;"></div>
<div class="report-toc">
  <a href="#개요" class="report-toc-row" data-no-popover="true"><span class="toc-number">1.</span><span class="toc-dots"></span><span class="toc-title">개요</span></a>
  <a href="#총평" class="report-toc-row" data-no-popover="true"><span class="toc-number">2.</span><span class="toc-dots"></span><span class="toc-title">총평</span></a>
  <a href="#권고-사항" class="report-toc-row" data-no-popover="true"><span class="toc-number">3.</span><span class="toc-dots"></span><span class="toc-title">권고 사항</span></a>
  <a href="#정보-수집-대상" class="report-toc-row" data-no-popover="true"><span class="toc-number">4.</span><span class="toc-dots"></span><span class="toc-title">정보 수집 대상</span></a>
  <a href="#서비스-열거" class="report-toc-row" data-no-popover="true"><span class="toc-number">5.</span><span class="toc-dots"></span><span class="toc-title">서비스 열거</span></a>
  <a href="#침투" class="report-toc-row" data-no-popover="true"><span class="toc-number">6.</span><span class="toc-dots"></span><span class="toc-title">침투</span></a>
  <a href="#접근-권한-유지" class="report-toc-row" data-no-popover="true"><span class="toc-number">7.</span><span class="toc-dots"></span><span class="toc-title">접근 권한 유지</span></a>
  <a href="#사후-정리" class="report-toc-row" data-no-popover="true"><span class="toc-number">8.</span><span class="toc-dots"></span><span class="toc-title">사후 정리</span></a>
  <a href="#모의해킹-수행-내용" class="report-toc-row" data-no-popover="true"><span class="toc-number">9.</span><span class="toc-dots"></span><span class="toc-title">모의해킹 수행 내용</span></a>
  <a href="#증적-자료-및-취약점" class="report-toc-row" data-no-popover="true"><span class="toc-number">10.</span><span class="toc-dots"></span><span class="toc-title">증적 자료 및 취약점</span></a>
</div>

---

### 개요

본 보고서는 개인 실습을 위한 2026년 12월 03일 14시부터 2026년 12월 일 시까지 진행된 lab 25 에 대한 모의해킹 보고서이다.

---

### 총평

개인 실습을 위한 모의해킹 대상으로 최고 권한 획득을 위한 목적으로 lab 25 을 진단 하였다. 이 테스트는 실제로 일어날 수 있는 보안 취약점을 공격자의 입장에서 실제 공격과 유사한 방식으로 공격을 시도하여 최고 권한을 획득하는 것에 목표를 두고 취약점 진단을 진행하였다. lab 25  을 대상으로 모의해킹 및 시스템 침투 테스트를 진행하는 과정에서 여러가지 심각한 취약점이 발견되었다. 공개된 네트워크에서

---

### 권고 사항

---

### 정보 수집 대상

개인 실습을 위한 모의해킹 lab 25 을 대상으로 취약점 점검을 진행하였다.
해당 대상인 lab 25 의 IP는 사설 IP이지만 자산 보호로 Masking처리 진행 하였다.

---

### 서비스 열거

개인 실습을 위한 모의 해킹 대상인 lab 25 에서 실행중인 서비스를 확인하고 관련 정보를 수집한다.
수집된 정보를 바탕으로 시스템으로 진입할 수 있는 잠재적 공격 경로에 대한 정보를 얻고 해당 시스템에서 어떤 어플리케이션이 동작하는지 파악하여 실제 침투를 진행하기 전 필요한 정보를 확보 할 수 있다. 실행중인 서비스이나 정보 수집 과정에서 공개 되지 않을 수 있다.

---

### 침투

개인 실습을 위한 모의해킹 대상인 lab 25 으로부터 최고 권한인 계정을 획득 하였다.

---

### 접근 권한 유지

공격자 입장에서 침투했을 때 일시적인 데이터 수집을 목표로 하지 않기에 지속적인 공격을 위해 시스템에 대한 접근 유지는 중요하다. 취약한 서비스의 버전이 업데이트 되거나 접근 계정의 비밀번호가 바뀌었을 때에도 지속적인 접근으로 최고 권한을 유지하기 위해 백도어나 계정을 생성할 수 있다. 해당 모의해킹 실습 대상에서는 진행하지 않았다

---

### 사후 정리

공격이 목적이 아닌 취약점 점검이 목적이므로 침투 테스트 중 생성된 흔적을 제거할 필요가 있다. 해당 실습 lab 25 에서는 추가적인 계정 생성이나 서비스 등록 및 도구 설치가 진행 하지 않아 제거 절차는 진행하지 않았다.

---

## 모의해킹 수행 내용

### 대상 - lab 25

#### 취약점 설명 :

#### 취약점 조치 방안 :

#### 심각도 :

#### 공격 재현 절차 :

---

### 증적 자료 및 취약점

![[Template/Image/Pasted image 20261203144128.png]]

```
└─$ sudo vi /etc/hosts

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ cat /etc/hosts
127.0.0.1	localhost
127.0.1.1	kali
10.129.244.79	lab25

::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

![[Template/Image/Pasted image 20261203145852.png]]

```
└─$ nmap -Pn -p- lab25 -sS
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-03 14:56 +0900
Nmap scan report for lab25 (10.129.244.79)
Host is up (0.094s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 85.17 seconds
```

![[Template/Image/Pasted image 20261203150128.png]]

```
└─$ nmap -Pn -p 22,80 lab25 -sSCV
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-03 15:00 +0900
Nmap scan report for lab25 (10.129.244.79)
Host is up (0.092s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.14 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   256 02:c8:a4:ba:c5:ed:0b:13:ef:b7:e7:d7:ef:a2:9d:92 (ECDSA)
|_  256 53:ea:be:c7:07:05:9d:aa:9f:44:f8:bf:32:ed:5c:9a (ED25519)
80/tcp open  http    nginx 1.24.0 (Ubuntu)
|_http-server-header: nginx/1.24.0 (Ubuntu)
|_http-title: Browsed
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 9.98 seconds
```

![[Template/Image/Pasted image 20261203150214.png]]

```
└─$ whatweb http://lab25
http://lab25 [200 OK] Country[RESERVED][ZZ], HTML5, HTTPServer[Ubuntu Linux][nginx/1.24.0 (Ubuntu)], IP[10.129.244.79], JQuery, Script, Title[Browsed], nginx[1.24.0]
```

![[Template/Image/Pasted image 20261203152142.png]]

```
└─$ gobuster dir -u http://lab25 -w ~/Desktop/common.txt
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://lab25
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /home/kali/Desktop/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
assets               (Status: 301) [Size: 178] [--> http://lab25/assets/]
images               (Status: 301) [Size: 178] [--> http://lab25/images/]
index.html           (Status: 200) [Size: 6708]
Progress: 4613 / 4613 (100.00%)
===============================================================
Finished
===============================================================
```

![[Template/Image/Pasted image 20261203152422.png]]
![[Template/Image/Pasted image 20261203152635.png]]

```
└─$ cp ~/Downloads/timer.zip .

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ cp ~/Downloads/replaceimages.zip .

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ cp ~/Downloads/fontify.zip .

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ ls
2026-12-03_15-04.png  2026-12-03_15-06.png    2026-12-03_15-24.png    fontify.zip        timer.zip
2026-12-03_15-05.png  2026-12-03_15-06_1.png  2026-12-03_15-24_1.png  replaceimages.zip

```

![[Template/Image/Pasted image 20261203152745.png]]

```
└─$ file fontify.zip replaceimages.zip timer.zip
fontify.zip:       Zip archive data, made by v3.0 UNIX, extract using at least v2.0, last modified Mar 19 2025 16:08:32, uncompressed size 274, method=deflate
replaceimages.zip: Zip archive data, made by v3.0 UNIX, extract using at least v2.0, last modified Mar 23 2025 10:40:20, uncompressed size 348, method=deflate
timer.zip:         Zip archive data, made by v3.0 UNIX, extract using at least v2.0, last modified Mar 20 2025 08:42:18, uncompressed size 273, method=deflate
```

![[Template/Image/Pasted image 20261203152947.png]]

```
└─$ mkdir fontify replaceimages timer

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ mv fontify.zip fontify

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ mv replaceimages.zip replaceimages

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ mv timer.zip timer

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ ls
fontify  replaceimages  ss  timer
```

![[Template/Image/Pasted image 20261203154354.png]]

```
└─$ ls
fontify  replaceimages  ss  timer

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ unzip fontify/fontify.zip -d fontify
Archive:  fontify/fontify.zip
  inflating: fontify/content.js
  inflating: fontify/manifest.json
  inflating: fontify/popup.html
  inflating: fontify/popup.js
  inflating: fontify/style.css

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ unzip replaceimages/replaceimages.zip -d replaceimages
Archive:  replaceimages/replaceimages.zip
  inflating: replaceimages/content.js
  inflating: replaceimages/manifest.json

┌──(kali㉿133)-[~/Desktop/lab/lab25]
└─$ unzip timer/timer.zip -d timer
Archive:  timer/timer.zip
  inflating: timer/manifest.json
  inflating: timer/popup.html
  inflating: timer/popup.js
  inflating: timer/style.css
```

![[Template/Image/Pasted image 20261203154702.png]]![[Template/Image/Pasted image 20261203154729.png]]

```
└─$ echo "fontify_manifest.json"; cat fontify/manifest.json|jq; echo "replaceimages_manifest.json";cat replaceimages/manifest.json|jq; echo "timer_manifest.json"; cat timer/manifest.json|jq
fontify_manifest.json
{
  "manifest_version": 3,
  "name": "Font Switcher",
  "version": "2.0.0",
  "description": "Choose a font to apply to all websites!",
  "permissions": [
    "storage",
    "scripting"
  ],
  "action": {
    "default_popup": "popup.html",
    "default_title": "Choose your font"
  },
  "content_scripts": [
    {
      "matches": [
        "<all_urls>"
      ],
      "js": [
        "content.js"
      ],
      "run_at": "document_idle"
    }
  ]
}
replaceimages_manifest.json
{
  "manifest_version": 3,
  "name": "Replace Images",
  "version": "1.0.0",
  "description": "Replaces every image on a page with one from a URL.",
  "permissions": [
    "scripting"
  ],
  "content_scripts": [
    {
      "matches": [
        "<all_urls>"
      ],
      "js": [
        "content.js"
      ],
      "run_at": "document_idle"
    }
  ]
}
timer_manifest.json
{
  "manifest_version": 3,
  "name": "Focus Timer",
  "version": "1.13.0",
  "description": "Simple Pomodoro-style timer to stay focused.",
  "permissions": [
    "notifications"
  ],
  "action": {
    "default_popup": "popup.html",
    "default_title": "Focus Timer"
  }
}
```

![[Template/Image/Pasted image 20261203161411.png]]

![[Template/Image/Pasted image 20261203161443.png]]

![[Template/Image/Pasted image 20261203161601.png]]

![[Template/Image/Pasted image 20261203161716.png]]

```
└─$ vi text.txt

┌──(kali㉿133)-[~/Desktop/lab/lab25/replaceimages]
└─$ head text.txt
[2249:2249:1203/071313.660383:VERBOSE1:chrome_crash_reporter_client.cc(182)] GetCollectStatsConsent(): is_official_chrome_build is false so returning false
[2249:2249:1203/071313.688465:VERBOSE1:chrome_crash_reporter_client.cc(182)] GetCollectStatsConsent(): is_official_chrome_build is false so returning false
[2256:2256:1203/071313.746760:VERBOSE1:cdm_registration.cc(234)] Choosing hinted Widevine 4.10.2891.0 from /opt/chrome-linux64/WidevineCdm/_platform_specific/linux_x64/libwidevinecdm.so
[2257:2257:1203/071313.746759:VERBOSE1:cdm_registration.cc(234)] Choosing hinted Widevine 4.10.2891.0 from /opt/chrome-linux64/WidevineCdm/_platform_specific/linux_x64/libwidevinecdm.so
[2256:2256:1203/071313.753026:INFO:cpu_info.cc(53)] Available number of cores: 2
[2257:2257:1203/071313.753033:INFO:cpu_info.cc(53)] Available number of cores: 2
[2257:2257:1203/071313.755176:VERBOSE1:zygote_main_linux.cc(201)] ZygoteMain: initializing 0 fork delegates
[2256:2256:1203/071313.755177:VERBOSE1:zygote_main_linux.cc(201)] ZygoteMain: initializing 0 fork delegates
[2249:2249:1203/071313.778244:VERBOSE1:config_dir_policy_loader.cc(121)] Skipping mandatory platform policies because no policy file was found at: /etc/opt/chrome_for_testing/policies/managed
[2249:2249:1203/071313.778294:VERBOSE1:config_dir_policy_loader.cc(121)] Skipping recommended platform policies because no policy file was found at: /etc/opt/chrome_for_testing/policies/recommended
```

![[Template/Image/Pasted image 20261203163112.png]]

```
└─$ cat text.txt|grep -inH 'http'
(표준 입력):161:[2279:2284:1203/071314.378242:VERBOSE1:network_delegate.cc(37)] NetworkDelegate::NotifyBeforeURLRequest: http://clients2.google.com/time/1/current?cup2key=8:rJ3_VbQkyT3Ut4i8xWfDDoDLOvbSdZ1VCG7TDTjsKs8&cup2hreq=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
(표준 입력):162:[2279:2284:1203/071314.388327:VERBOSE1:network_delegate.cc(37)] NetworkDelegate::NotifyBeforeURLRequest: http://browsedinternals.htb/
(표준 입력):163:[2279:2284:1203/071314.388528:VERBOSE1:network_delegate.cc(37)] NetworkDelegate::NotifyBeforeURLRequest: http://localhost/
(표준 입력):164:[2279:2284:1203/071314.388912:VERBOSE1:network_delegate.cc(37)] NetworkDelegate::NotifyBeforeURLRequest: https://accounts.google.com/ListAccounts?gpsia=1&source=ChromiumBrowser&json=standard
```

![[Template/Image/Pasted image 20261203163410.png]]

```
└─$ sudo vi /etc/hosts

┌──(kali㉿133)-[~/Desktop/lab/lab25/replaceimages]
└─$ cat /etc/hosts
127.0.0.1	localhost
127.0.1.1	kali
10.129.244.79	lab25	browsedinternals.htb

::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

![[Template/Image/Pasted image 20261203163619.png]]

```
└─$ gobuster dir -u http://browsedinternals.htb -w ~/Desktop/common.txt
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://browsedinternals.htb
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /home/kali/Desktop/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
explore              (Status: 303) [Size: 41] [--> /explore/repos]
favicon.ico          (Status: 301) [Size: 58] [--> /assets/img/favicon.png]
issues               (Status: 303) [Size: 38] [--> /user/login]
notifications        (Status: 303) [Size: 38] [--> /user/login]
sitemap.xml          (Status: 200) [Size: 301]
v2                   (Status: 401) [Size: 50]
Progress: 4613 / 4613 (100.00%)
===============================================================
Finished
===============================================================
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```
