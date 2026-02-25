<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>PXE 기반 OS 자동 프로비저닝 아키텍처</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            line-height: 1.6;
            background-color: #ffffff;
            color: #222;
        }
        h1 {
            border-bottom: 2px solid #ddd;
            padding-bottom: 10px;
        }
        h2 {
            margin-top: 30px;
        }
        img {
            max-width: 100%;
            margin: 20px 0;
            border: 1px solid #ddd;
        }
        ul, ol {
            margin-left: 20px;
        }
        code {
            background-color: #f4f4f4;
            padding: 2px 6px;
            border-radius: 4px;
        }
        .section {
            margin-bottom: 30px;
        }
    </style>
</head>
<body>

<h1>PXE 기반 OS 자동 프로비저닝 아키텍처</h1>

<img src="images/pxe-os-provisioning-architecture.png" alt="PXE Architecture">

<div class="section">
    <h2>목적</h2>
    <p>
        모든 노드(Control / Worker / Storage)를 동일 Kickstart 템플릿 기반
        무인 자동 설치 구조로 표준화한다.
        노드 역할은 OS 설치 이후 Ansible 단계에서 결정된다.
    </p>
</div>

<div class="section">
    <h2>PXE 서버 구성 (bootstrap: 192.168.0.101)</h2>
    <ul>
        <li><strong>DHCP</strong> – IP 할당 및 PXE Boot 정보 전달<br>
            <code>/etc/dhcp/dhcpd.conf</code>
        </li>
        <li><strong>TFTP</strong> – Bootloader, Kernel 제공<br>
            <code>/var/lib/tftpboot</code>
        </li>
        <li><strong>FTP</strong> – Rocky 9 Repository 및 Kickstart 제공<br>
            <code>/var/ftp/pub/rockypxe.ks</code>
        </li>
    </ul>
</div>

<div class="section">
    <h2>설치 흐름</h2>
    <ol>
        <li>VM PXE Boot 활성화</li>
        <li>DHCP 응답 수신</li>
        <li>TFTP에서 Bootloader 및 Kernel 로드</li>
        <li>Kickstart 기반 무인 설치 수행</li>
        <li>OS 설치 완료 후 재부팅</li>
    </ol>
</div>

<div class="section">
    <h2>결과</h2>
    <ul>
        <li>수동 설치 제거</li>
        <li>모든 노드 동일 OS 상태 보장</li>
        <li>PXE 재설치 + Ansible 재적용으로 복구 가능</li>
    </ul>
</div>

</body>
</html>