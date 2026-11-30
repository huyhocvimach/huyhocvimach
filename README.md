<div align="center">

<!-- 1. BANNER NỀN ĐỘNG CHỦ ĐỀ VI MẠCH (SVG ANIMATED) -->
<a href="https://huyhocvimach.github.io">
  <svg width="100%" viewBox="0 0 920 220" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#070B14"/>
        <stop offset="55%" stop-color="#0D172A"/>
        <stop offset="100%" stop-color="#06121F"/>
      </linearGradient>
      <linearGradient id="accentCyan" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stop-color="#00E5FF"/>
        <stop offset="100%" stop-color="#38BDF8"/>
      </linearGradient>
      <pattern id="gridPat" width="24" height="24" patternUnits="userSpaceOnUse">
        <path d="M 24 0 L 0 0 0 24" fill="none" stroke="#1E293B" stroke-width="0.6"/>
      </pattern>
    </defs>

    <!-- Nền mạch điện tối -->
    <rect width="920" height="220" rx="12" fill="url(#bgGrad)"/>
    <rect width="920" height="220" rx="12" fill="url(#gridPat)" opacity="0.65"/>

    <!-- Đường bus chạy xung tín hiệu -->
    <path d="M 0 42 H 210 L 245 77 H 670 L 705 42 H 920" fill="none" stroke="#1E3A5F" stroke-width="1.5"/>
    <path d="M 0 178 H 180 L 215 143 H 710 L 745 178 H 920" fill="none" stroke="#1E3A5F" stroke-width="1.5"/>

    <!-- Xung sáng chạy dọc đường bus -->
    <circle cx="0" cy="42" r="3.5" fill="#00E5FF">
      <animateMotion path="M 0 42 H 210 L 245 77 H 670 L 705 42 H 920" dur="4.2s" repeatCount="indefinite"/>
    </circle>
    <circle cx="920" cy="178" r="3.5" fill="#38BDF8">
      <animateMotion path="M 920 178 H 745 L 710 143 H 215 L 180 178 H 0" dur="5s" repeatCount="indefinite"/>
    </circle>

    <!-- Khung vi mạch trung tâm -->
    <rect x="190" y="34" width="540" height="152" rx="10" fill="#091120" stroke="#0284C7" stroke-width="1.2"/>

    <!-- Chân pin 2 bên -->
    <g fill="#334155">
      <rect x="176" y="54" width="14" height="5" rx="1"/>
      <rect x="176" y="72" width="14" height="5" rx="1"/>
      <rect x="176" y="90" width="14" height="5" rx="1"/>
      <rect x="176" y="108" width="14" height="5" rx="1"/>
      <rect x="176" y="126" width="14" height="5" rx="1"/>
      <rect x="176" y="144" width="14" height="5" rx="1"/>
      <rect x="176" y="162" width="14" height="5" rx="1"/>

      <rect x="730" y="54" width="14" height="5" rx="1"/>
      <rect x="730" y="72" width="14" height="5" rx="1"/>
      <rect x="730" y="90" width="14" height="5" rx="1"/>
      <rect x="730" y="108" width="14" height="5" rx="1"/>
      <rect x="730" y="126" width="14" height="5" rx="1"/>
      <rect x="730" y="144" width="14" height="5" rx="1"/>
      <rect x="730" y="162" width="14" height="5" rx="1"/>
    </g>

    <!-- Chữ chính -->
    <text x="460" y="86" text-anchor="middle" fill="#F8FAFC" font-family="Segoe UI, Roboto, Arial, sans-serif" font-size="28" font-weight="700" letter-spacing="4">VO NHAT HUY</text>
    <text x="460" y="114" text-anchor="middle" fill="#7DD3FC" font-family="Consolas, monospace" font-size="13" letter-spacing="1.5">IC DESIGN STUDENT · HCMUTE · RTL &amp; DIGITAL LOGIC</text>

    <!-- Dải tín hiệu nhấp nháy dưới chữ -->
    <rect x="275" y="134" width="370" height="28" rx="6" fill="#0F172A" stroke="#1E293B"/>
    <text x="460" y="153" text-anchor="middle" fill="#38BDF8" font-family="Consolas, monospace" font-size="12">
      [ CLK: 50MHz ]   [ RTL: VERILOG ]   [ LINUX: WSL2 ]   [ TARGET: IC DESIGN ]
      <animate attributeName="opacity" values="0.55;1;0.55" dur="2.4s" repeatCount="indefinite"/>
    </text>
  </svg>
</a>

<br/>

<!-- 2. 4 PHÍM ĐIỀU HƯỚNG CÓ NỘI DUNG RÕ RÀNG & ĐỒNG BỘ TÔNG TỐI -->
<table width="100%">
  <tr>
    <td width="25%" align="center" bgcolor="#0B1324">
      <a href="#01--hardware--bare-metal-c"><strong>01 · Bare-metal C</strong></a><br/>
      <sub>Thanh ghi DDRB/PORTB, bitmask &amp; Makefile</sub>
    </td>
    <td width="25%" align="center" bgcolor="#0B1324">
      <a href="#02--digital-logic--verilog"><strong>02 · Logic &amp; Verilog</strong></a><br/>
      <sub>Đại số Boole, cổng logic, RTL &amp; sóng</sub>
    </td>
    <td width="25%" align="center" bgcolor="#0B1324">
      <a href="#03--linux--eda-workflow"><strong>03 · Linux &amp; Workflow</strong></a><br/>
      <sub>Ubuntu WSL2, avr-gcc, Git &amp; GitHub</sub>
    </td>
    <td width="25%" align="center" bgcolor="#0B1324">
      <a href="#04--academic--career-roadmap"><strong>04 · Lộ trình IC Design</strong></a><br/>
      <sub>HCMUTE, GPA nền tảng &amp; Intern/Fresher</sub>
    </td>
  </tr>
</table>

<!-- 3. NÚT MỞ TRANG WEB CHÍNH GỌN, SẠCH, ĐÚNG TÔNG -->
<a href="https://huyhocvimach.github.io">
  <img src="https://img.shields.io/badge/PORTFOLIO%20WEB-huyhocvimach.github.io-0891B2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Mở trang web chính" />
</a>

</div>

---

## 01 · Hardware & Bare-metal C
Làm chủ phần cứng cấp thanh ghi (`DDRB`, `PORTB`), thao tác bitmask (`<<`, `|`, `^`) và quy trình biên dịch/nạp qua dòng lệnh thay vì phụ thuộc hoàn toàn vào thư viện có sẵn.

<svg width="100%" viewBox="0 0 920 64" xmlns="http://www.w3.org/2000/svg">
  <rect width="920" height="64" rx="8" fill="#091120" stroke="#1E293B"/>
  <text x="20" y="25" fill="#38BDF8" font-family="Consolas, monospace" font-size="12">REG_MAP // DDRB |= (1 &lt;&lt; DDB5)  |  PORTB ^= (1 &lt;&lt; PORTB5)</text>
  <!-- Thanh bit 8-bit chuyển động -->
  <g transform="translate(20, 34)">
    <rect x="0" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="12" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
    <rect x="28" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="40" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
    <rect x="56" y="0" width="24" height="18" rx="3" fill="#0284C7">
      <animate attributeName="fill" values="#0284C7;#38BDF8;#0284C7" dur="1.2s" repeatCount="indefinite"/>
    </rect><text x="68" y="13" text-anchor="middle" fill="#FFFFFF" font-family="monospace" font-size="11">1</text>
    <rect x="84" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="96" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
    <rect x="112" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="124" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
    <rect x="140" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="152" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
    <rect x="168" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="180" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
    <rect x="196" y="0" width="24" height="18" rx="3" fill="#1E293B"/><text x="208" y="13" text-anchor="middle" fill="#94A3B8" font-family="monospace" font-size="11">0</text>
  </g>
  <text x="900" y="47" text-anchor="end" fill="#64748B" font-family="Consolas, monospace" font-size="11">PB5 TOGGLE · 500ms</text>
</svg>

---

## 02 · Digital Logic & Verilog
Xây dựng nền tảng mạch số từ Đại số Boole, rút gọn bìa Karnaugh, biến đổi cổng NAND/NOR đến mô tả mạch RTL bằng Verilog, Testbench và phân tích dạng sóng.

<svg width="100%" viewBox="0 0 920 64" xmlns="http://www.w3.org/2000/svg">
  <rect width="920" height="64" rx="8" fill="#091120" stroke="#1E293B"/>
  <text x="20" y="22" fill="#22D3EE" font-family="Consolas, monospace" font-size="12">WAVEFORM // CLK &amp; RTL SIGNAL TRACE</text>
  <!-- Sóng xung vuông động -->
  <path d="M 20 50 H 50 V 32 H 80 V 50 H 110 V 32 H 140 V 50 H 170 V 32 H 200 V 50 H 230 V 32 H 260 V 50" fill="none" stroke="#00E5FF" stroke-width="2"/>
  <circle cx="20" cy="50" r="4" fill="#38BDF8">
    <animateMotion path="M 0 0 H 30 V -18 H 60 V 0 H 90 V -18 H 120 V 0 H 150 V -18 H 180 V 0 H 210 V -18 H 240 V 0" dur="3s" repeatCount="indefinite"/>
  </circle>
  <text x="900" y="42" text-anchor="end" fill="#64748B" font-family="Consolas, monospace" font-size="11">BOOLEAN · NAND/NOR · RTL · TB</text>
</svg>

---

## 03 · Linux & EDA Workflow
Rèn tác phong làm việc trên môi trường dòng lệnh Ubuntu (WSL2), tự động hóa biên dịch với `Makefile` và quản lý lịch sử mã nguồn mạch/code rõ ràng trên Git & GitHub.

<svg width="100%" viewBox="0 0 920 64" xmlns="http://www.w3.org/2000/svg">
  <rect width="920" height="64" rx="8" fill="#091120" stroke="#1E293B"/>
  <text x="20" y="25" fill="#38BDF8" font-family="Consolas, monospace" font-size="12">
    $ make &amp;&amp; git status
    <animate attributeName="opacity" values="0.65;1;0.65" dur="2.2s" repeatCount="indefinite"/>
  </text>
  <rect x="20" y="35" width="420" height="14" rx="4" fill="#0F172A"/>
  <rect x="20" y="35" width="280" height="14" rx="4" fill="#0284C7">
    <animate attributeName="width" values="120;420;120" dur="3.6s" repeatCount="indefinite"/>
  </rect>
  <text x="900" y="46" text-anchor="end" fill="#64748B" font-family="Consolas, monospace" font-size="11">UBUNTU WSL2 · AVR-GCC · GIT</text>
</svg>

---

## 04 · Academic & Career Roadmap
Sinh viên ngành Công nghệ Kỹ thuật Thiết kế Vi mạch tại **HCMUTE**, giữ nhịp học tập kỷ luật để hướng tới vị trí **Intern / Fresher** mảng Digital IC Design & Verification.

<svg width="100%" viewBox="0 0 920 64" xmlns="http://www.w3.org/2000/svg">
  <rect width="920" height="64" rx="8" fill="#091120" stroke="#1E293B"/>
  <line x1="60" y1="32" x2="860" y2="32" stroke="#1E3A5F" stroke-width="2"/>
  <circle cx="140" cy="32" r="6" fill="#00E5FF"/>
  <text x="140" y="52" text-anchor="middle" fill="#94A3B8" font-family="Consolas, monospace" font-size="10">FOUNDATION</text>

  <circle cx="380" cy="32" r="6" fill="#38BDF8"/>
  <text x="380" y="52" text-anchor="middle" fill="#94A3B8" font-family="Consolas, monospace" font-size="10">DIGITAL &amp; RTL</text>

  <circle cx="620" cy="32" r="6" fill="#0284C7"/>
  <text x="620" y="52" text-anchor="middle" fill="#94A3B8" font-family="Consolas, monospace" font-size="10">INTERNSHIP</text>

  <circle cx="820" cy="32" r="7" fill="#22D3EE">
    <animate attributeName="r" values="6;9;6" dur="2s" repeatCount="indefinite"/>
  </circle>
  <text x="820" y="52" text-anchor="middle" fill="#E2E8F0" font-family="Consolas, monospace" font-size="10">FRESHER IC</text>
</svg>
