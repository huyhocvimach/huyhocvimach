<div align="center">

<a href="https://huyhocvimach.github.io">
  <img src="./banner_portfolio.gif" alt="Vo Nhat Huy — IC Design & Digital Logic" width="100%" />
</a>

<br/><br/>

<table>
  <tr>
    <td align="center"><a href="#01--hardware--bare-metal-c"><strong>01 · Bare-metal C</strong></a><br/><sub>DDRB · PORTB · Bitmask</sub></td>
    <td align="center"><a href="#02--digital-logic--verilog"><strong>02 · Logic &amp; Verilog</strong></a><br/><sub>Boole · RTL · Waveform</sub></td>
    <td align="center"><a href="#03--linux--eda-workflow"><strong>03 · Linux &amp; Workflow</strong></a><br/><sub>WSL2 · Makefile · Git</sub></td>
    <td align="center"><a href="#04--academic--career-roadmap"><strong>04 · Lộ trình IC</strong></a><br/><sub>HCMUTE · IC Design</sub></td>
  </tr>
</table>

<a href="https://huyhocvimach.github.io">
  <img src="https://img.shields.io/badge/Trang%20Web%20Ch%C3%ADnh-huyhocvimach.github.io-111827?style=for-the-badge" alt="Trang Web Chính" />
</a>

</div>

---

### 01 · Hardware & Bare-metal C
Làm chủ phần cứng cấp thanh ghi (`DDRB`, `PORTB`), thao tác bitmask (`<<`, `|`, `^`) và quy trình biên dịch/nạp qua dòng lệnh thay vì phụ thuộc hoàn toàn vào thư viện có sẵn.

```text
[ PB7  PB6  PB5  PB4  PB3  PB2  PB1  PB0 ]
[  x    x   [1]    x    x    x    x    x  ]  -->  DDRB |= (1 << DDB5)  |  PORTB ^= (1 << PORTB5)
