<div align="center">
  <img src="banner.gif" width="100%" alt="Silicon & RTL Design Banner" />
  <br><br>
  <img src="https://img.shields.io/badge/Focus-Front--End_RTL_Design-007ACC?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/HDL-Verilog_%26_SystemVerilog-00599C?style=flat-square" alt="HDL" />
  <img src="https://img.shields.io/badge/OS-Ubuntu_Linux_(WSL2)-E95420?style=flat-square" alt="OS" />
  <img src="https://img.shields.io/badge/University-HCMUTE-2EA44F?style=flat-square" alt="HCMUTE" />
</div>

---

### ⚡ `module huyhocvimach` — Hardware Profile

```verilog
module huyhocvimach #(
    parameter NAME       = "Vo Nhat Huy",
    parameter UNIVERSITY = "HCMUTE - IC Design Engineering",
    parameter ROLE       = "Aspiring RTL Design & Verification Engineer"
)(
    input  wire clk_daily,        // Luyện tư duy mạch số & giải bài trên HDLBits
    input  wire rst_n,            // Kiên trì sửa lỗi từ phần cứng đến dạng sóng
    output wire ready_for_intern  // Mục tiêu: Thực tập sinh Thiết kế Vi mạch
);

    // Chuyển hóa lý thuyết Kỹ thuật số thành từng khối cổng logic & Flip-Flop thực tế
    assign ready_for_intern = (clk_daily && rst_n) ? 1'b1 : 1'b0;

endmodule
```

---

### 🛠️ EDA & Hardware Toolchain

| Tầng công việc | Công cụ & Ngôn ngữ | Ứng dụng thực tế |
| :--- | :--- | :--- |
| **RTL & Embedded** | `Verilog HDL` • `Bare-Metal C` | Mô tả kiến trúc mạch số & lập trình thanh ghi phần cứng |
| **Simulation & View** | `Icarus Verilog` • `GTKWave` | Biên dịch Testbench, mô phỏng và phân tích dạng sóng xung vuông |
| **Logic Synthesis** | `Yosys` | Tổng hợp mã RTL thành sơ đồ cổng logic (Gate-level Netlist) |
| **Dev Environment** | `Ubuntu (WSL2)` • `VS Code` • `Git` | Làm việc trên môi trường dòng lệnh Linux và quản lý mã nguồn |

---

### 🔬 Silicon Lab — Lộ trình dự án thực hành

Toàn bộ mã nguồn thiết kế, kịch bản kiểm thử (Testbench) và sơ đồ mạch được lưu trữ tại kho **[verilog-rtl-learning-](https://github.com/huyhocvimach/verilog-rtl-learning-)**:

- [x] **Giai đoạn 0:** Thiết lập trạm mô phỏng Linux (`iverilog`, `gtkwave`, `yosys`) & thiết kế 6 cổng logic cơ bản (`bai0_basic_gates`)
- [ ] **Giai đoạn 1:** Mạch tổ hợp — Bộ ghép kênh `MUX 4-to-1`, Bộ giải mã `Decoder 3-to-8` & Bộ cộng (`ALU` cơ bản)
- [ ] **Giai đoạn 2:** Mạch tuần tự — `Flip-Flop`, Thanh ghi dịch, Bộ đếm & Máy trạng thái hữu hạn (`FSM`)
- [ ] **Giai đoạn 3:** Giao thức truyền thông phần cứng (`UART`, `SPI`, `FIFO`)
- [ ] **Giai đoạn 4:** Thiết kế lõi vi xử lý **RISC-V 32-bit** hoàn chỉnh

---

### 📫 Kết nối

- **GitHub:** [@huyhocvimach](https://github.com/huyhocvimach)
- **Chuyên ngành:** Công nghệ Kỹ thuật Thiết kế Vi mạch — ĐH Công nghệ Kỹ thuật TP.HCM (HCMUTE)
