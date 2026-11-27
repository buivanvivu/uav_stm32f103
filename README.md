# uav_stm32f103
đây là 1 file tự build uav
THIẾT KẾ VÀ PHÁT TRIỂN BỘ ĐIỀU KHIỂN BAY UAV






1. Giới thiệu dự án

Dự án nghiên cứu, thiết kế và phát triển bộ điều khiển bay (Flight Controller – FC) cho thiết bị bay không người lái bốn động cơ (Quadcopter UAV) sử dụng vi điều khiển STM32F103.

Hệ thống được phát triển theo kiến trúc điều khiển thời gian thực, thực hiện các nhiệm vụ thu thập dữ liệu cảm biến, xử lý tín hiệu, ước lượng tư thế, điều khiển động cơ và ổn định trạng thái bay của UAV.

Dự án bao gồm cả quá trình thiết kế phần cứng, phát triển firmware, xây dựng thuật toán điều khiển và kiểm thử hệ thống thực tế.

2. Mục tiêu nghiên cứu

Thiết kế bộ điều khiển bay trên nền tảng STM32.

Thiết kế sơ đồ nguyên lý và mạch in PCB.

Xây dựng firmware điều khiển thời gian thực.

Thu thập dữ liệu gia tốc và vận tốc góc từ cảm biến IMU.

Xây dựng thuật toán lọc nhiễu cảm biến.

Ước lượng tư thế của UAV.

Phát triển thuật toán điều khiển PID.

Giao tiếp với bộ thu ExpressLRS.

Điều khiển động cơ thông qua tín hiệu PWM.

Tối ưu tốc độ xử lý và độ trễ hệ thống.

Xây dựng cơ chế đảm bảo an toàn khi xảy ra lỗi.

3. Thông số phần cứng

Thành phần

Thông số

Vi điều khiển

STM32F103C8T6

Kiến trúc vi xử lý

ARM Cortex-M3

Tần số CPU

72 MHz

Cảm biến IMU

ICM-20602

Bộ thu tín hiệu

ExpressLRS 2.4 GHz

ESC

30A

Động cơ

Brushless 2205 2300KV

Pin

LiPo 4S

Điện áp hoạt động MCU

3.3V

Giao tiếp nạp và debug

SWD

4. Thông số kỹ thuật mục tiêu

Thông số

Giá trị

Tần số hệ thống

72 MHz

Giao tiếp IMU

SPI

Tần số lấy mẫu IMU

1000 Hz

Tần số vòng điều khiển vận tốc góc

1000 Hz (dự kiến)

Giao tiếp bộ thu

UART

Giao thức điều khiển

CRSF

Tín hiệu điều khiển ESC

PWM

Tần số PWM

400 Hz

Độ rộng xung PWM

1000–2000 µs

Số kênh động cơ

4

Thuật toán điều khiển

PID

Kiến trúc hệ thống

Điều khiển thời gian thực
