<h1>PXE 기반 OS 자동 프로비저닝</h1>

<p>
본 인프라는 PXE 네트워크 부팅을 활용하여
Rocky Linux 노드를 자동으로 설치하는 구조로 설계하였다.
</p>

<p>
PXE 서버(192.168.0.101)를 중심으로
DHCP → TFTP → Kickstart → Repository 흐름을 통해
운영체제가 자동 설치된다.
</p>

<hr>

<img src="https://github.com/user-attachments/assets/52106ea1-1379-4e1c-bede-a03743ec8246" style="width:100%;">

<hr>

<details>
<summary><strong>1️⃣ PXE 동작 흐름</strong></summary>

<pre>
Client Boot
   │
   ▼
DHCP Request
   │
   ▼
PXE Boot 정보 전달
(next-server / pxelinux.0)
   │
   ▼
TFTP Server
(pxelinix.0 / kernel / initrd)
   │
   ▼
Kickstart 파일 로드
   │
   ▼
Rocky Linux Repository
(BaseOS / AppStream)
   │
   ▼
OS 자동 설치 완료
</pre>

<p>
PXE 네트워크 부팅을 통해
운영체제 설치 과정이 완전히 자동화된다.
</p>

</details>

<hr>

<details>
<summary><strong>2️⃣ DHCP 서버 구성</strong></summary>

<p>
DHCP 서버는 PXE 클라이언트에게
IP 주소와 부팅 정보를 전달한다.
</p>

<ul>
<li>PXE 네트워크: 192.168.0.0/24</li>
<li>PXE Server: 192.168.0.101</li>
<li>Bootloader: pxelinux.0</li>
</ul>

<h4>PXE DHCP 옵션</h4>

<pre>
next-server 192.168.0.101;
filename "pxelinux.0";
</pre>

<p>
클라이언트는 DHCP 응답을 통해
PXE 서버 위치와 Bootloader 정보를 전달받는다.
</p>

</details>

<hr>

<details>
<summary><strong>3️⃣ TFTP 서버 구성</strong></summary>

<p>
TFTP 서버는 PXE 부팅에 필요한
커널과 초기 RAM 디스크를 전달한다.
</p>

<h4>PXE Boot 파일</h4>

<ul>
<li>pxelinux.0</li>
<li>vmlinuz</li>
<li>initrd.img</li>
</ul>

<h4>TFTP 디렉토리 구조</h4>

<pre>
/var/lib/tftpboot
 ├ pxelinux.0
 ├ vmlinuz
 ├ initrd.img
 └ pxelinux.cfg
     └ default
</pre>

<p>
pxelinux.cfg/default 파일을 통해
PXE 부팅 메뉴 및 설치 커널 옵션을 정의한다.
</p>

</details>

<hr>

<details>
<summary><strong>4️⃣ Kickstart 자동 설치</strong></summary>

<p>
Kickstart는 OS 설치 과정을 자동화하는
설정 파일이다.
</p>

<h4>Kickstart 주요 구성</h4>

<ul>
<li>디스크 파티션 자동 설정</li>
<li>네트워크 자동 구성</li>
<li>패키지 자동 설치</li>
<li>root 계정 설정</li>
</ul>

<h4>Kickstart 파일 위치</h4>

<pre>
ftp://192.168.0.101/pub/rockypxe.ks
</pre>

<p>
PXE 커널 옵션에서 Kickstart 파일을 호출하여
무인 설치를 수행한다.
</p>

</details>

<hr>

<details>
<summary><strong>5️⃣ Rocky Linux Repository</strong></summary>

<p>
OS 설치를 위해 Rocky Linux 패키지 저장소를
FTP 서버로 제공한다.
</p>

<ul>
<li>Rocky Linux 9.3 BaseOS</li>
<li>Rocky Linux 9.3 AppStream</li>
</ul>

<h4>Repository 구조</h4>

<pre>
/var/ftp/pub
 ├ BaseOS
 └ AppStream
</pre>

<p>
Kickstart 파일에서 해당 Repository를 참조하여
패키지 설치가 진행된다.
</p>

</details>

<hr>

<details>
<summary><strong>6️⃣ PXE 서버 구조</strong></summary>

<p>
PXE 서버는 다음 구성 요소를 통합하여
OS 자동 설치 환경을 제공한다.
</p>

<ul>
<li>DHCP Server</li>
<li>TFTP Server</li>
<li>FTP Repository</li>
<li>Kickstart 자동 설치 파일</li>
</ul>

<p>
이 구조를 통해
네트워크 부팅만으로 노드 OS 설치가 가능하다.
</p>

</details>

<hr>

<details>
<summary><strong>7️⃣ 설계 특징</strong></summary>

<ul>
<li>Control / Worker / Storage 노드 동일 OS 템플릿 사용</li>
<li>노드 역할은 OS 설치 이후 Ansible에서 결정</li>
<li>PXE 기반 재설치로 노드 복구 가능</li>
<li>동일 환경 재현 가능한 인프라 구축</li>
</ul>

</details>