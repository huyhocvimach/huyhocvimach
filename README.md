<div align="center">

<!-- THANH TOPBAR & BANNER NỀN ĐỘNG CHỦ ĐỀ VI MẠCH -->
<a href="https://huyhocvimach.github.io">
  <img src="./topbar.svg" alt="Topbar Navigation" width="100%" />
</a>

<a href="https://huyhocvimach.github.io">
  <img src="./banner_portfolio.gif" alt="Vo Nhat Huy — IC Design & Digital Logic" width="100%" />
</a>

<br/><br/>

<!-- HỆ THỐNG 4 NÚT ĐIỀU HƯỚNG SVG TÙY CHỈNH CỦA BẠN -->
<table>
  <tr>
    <td align="center" width="25%">
      <a href="#01--hardware--bare-metal-c">
        <img src="./btn_01.svg" alt="01 Bare-metal C" width="100%" />
      </a>
    </td>
    <td align="center" width="25%">
      <a href="#02--digital-logic--verilog">
        <img src="./btn_02.svg" alt="02 Logic & Verilog" width="100%" />
      </a>
    </td>
    <td align="center" width="25%">
      <a href="#03--linux--eda-workflow">
        <img src="./btn_03.svg" alt="03 Linux & Workflow" width="100%" />
      </a>
    </td>
    <td align="center" width="25%">
      <a href="#04--academic--career-roadmap">
        <img src="./btn_04.svg" alt="04 Lộ trình IC" width="100%" />
      </a>
    </td>
  </tr>
</table>

<br/>

<!-- LIÊN KẾT TRANG WEB CHÍNH & HỒ SƠ -->
<a href="https://huyhocvimach.github.io">
  <img src="https://img.shields.io/badge/PORTFOLIO_WEB-huyhocvimach.github.io-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio Web" />
</a>
<a href="https://github.com/huyhocvimach?tab=repositories">
  <img src="https://img.shields.io/badge/REPOSITORIES-M%C3%A3_Ngu%E1%BB%93n_%26_Lab-0F172A?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Repositories" />
</a>

<br/><br/>

> **Võ Nhật Huy (`huyhocvimach`)** · Sinh viên ngành **Công nghệ Kỹ thuật Thiết kế Vi mạch** tại **HCMUTE**  
> Tư duy đi từ bản chất vật lý & phần cứng cấp thanh ghi đến mô tả mạch số **RTL / Verilog** trên nền tảng **Linux (WSL2)**.

</div>

---

## 01 · Hardware & Bare-metal C
Thay vì gọi các hàm thư viện che giấu phần cứng (`digitalWrite()`), mình tập trung bóc tách "hộp đen" của vi điều khiển **ATmega328P**, làm việc trực tiếp với các thanh ghi ánh xạ bộ nhớ (Memory-Mapped I/O) và cấu trúc Port 8-bit (`Port B`, `Port C`, `Port D`).

* **Cấu hình hướng dữ liệu (`DDRx`):** Sử dụng mặt nạ bit (`1 << DDB5`) kết hợp phép toán logic `OR` (`|=`) để thiết lập chân `PB5` (Digital Pin 13) làm ngõ ra mà giữ nguyên toàn bộ trạng thái các chân còn lại trên Port B.
* **Điều khiển trạng thái & Đảo bit (`PORTx`):** Ứng dụng phép toán `XOR` (`^=`) để lật trạng thái logic (`0V` $\leftrightarrow$ `5V`) chính xác tại vị trí bit mục tiêu.
* **Mô hình kiểm thử Mini-ATE:** Dùng vi điều khiển làm bộ phát xung nhịp, bơm tín hiệu kiểm thử vào các mạch bán dẫn rời (Transistor BJT, IC logic 74HC) trên Breadboard để kiểm chứng bảng chân trị thực tế.

```text
[ PB7  PB6  PB5  PB4  PB3  PB2  PB1  PB0 ]   <-- Port B (8-bit Hardware Register)
[  x    x   [1]    x    x    x    x    x  ]   --> DDRB  |= (1 << DDB5);    // Set PB5 as OUTPUT
[  x    x  [0/1]   x    x    x    x    x  ]   --> PORTB ^= (1 << PORTB5);  // Toggle LED state
