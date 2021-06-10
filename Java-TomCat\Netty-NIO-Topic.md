# SpringBoot TomCat Application Server Setup
  
> S: How do We set up our server about cores and threads?\
> T: **Using Server with CPU 2 Cores - 4 Threads.**

T: Do you have any questions about the answer?\
S: Yes, I have 2 questions for you. They are:

1. Why do we use CPU 2 Cores - 4 Threads?
2. Is It OK to set 2 Cores - 100 threads?

Before we start, please take a look in the below picture.

## CPU 2-Cores, 4-Threads

[[/Images/Java/NIO/Java_NIO_1.jpg|ALT TEXT]]

Ok. Now, let start with the second question first. ***"Is It OK to set 2 Cores - 100 threads?"*** Yes, We can do it. No problem! BUT... We need more information before do that.

## Definitions and Limits
1. **CPU bound:** is the concept that a function occupies CPU computation time. Encode/Decode is a very CPU-intensive operation.
2. With a 2-core server, its maximum I/O processing capacity is only 2. We can set to 10 cores - 100 threads, it is still 2 cores and can handle 2 I/O threads concurrently.

## Look and Feel
[[/Images/Java/NIO/JAVA_NIO_2.jpg|ALT TEXT]]



Is It OK to set 2 Cores - 100 threads? => Yes, We can do it.

One Core of the CPU is used to handle I/O process. As a CPU with 2 cores, the 


- Anh tạm vẽ lại cái kiến trúc hiện tại mà JAVA mình đang sử dụng
- TOMCAT hay NETTY đều giống na ná nhau
- Tại sao lại 2 core 4 Threads , mình có thể settings 2 core 100 threads cũng được, ko có vấn đề gì nha
- 1 CORE của CPU sẽ đảm nhiệm điều khiển I/O process
- CPU bound là khái niệm mà 1 function chiếm dụng thời gian tính toán của CPU
- Với server 2 core, thì năng lực xử lý I/O của nó tối đa chỉ là 2. Nên có setting lên 10 core, 100 threads thì nó vẫn là 2 core và xử lý đồng thời được 2 luồng I/O
- Những gì đụng tới decode/encode nó sẽ ngốn CPU bound
- Sau khi request đc decode nó sẽ được đưa vào xử lý ở một thread khác, thread này sẽ được lấy từ threadPool mà mình cấu hình là 4 threads hay 100 threads. Tùy vào nhu cầu sử dụng. Linux có thiết lập 1 process tối đa tạo đc N thread. 
- Tạo thread quá nhiều sẽ ngốn RAM của hệ thống. 1 Thread đc sinh ra cần cấp phát stack memory và heap memory cho nó. Nên dựa vào yếu tố này, cần tránh tạo quá nhiều threads. Với 2 core, tối ưu là nên 4-10 threads là hiệu quả.
- Khi 1 THREAD đươc sinh ra nó sẽ kết thúc khi toàn bộ function trong thread được xử lý xong. Nếu có 1 function xử lý quá lâu, thì thread sẽ dừng lại chờ cho tới khi function đó finish. Lúc này nếu có 1 request gửi đến, thì 1 THREAD mới lại được sinh ra trong POOL. Cứ như vậy POOL sẽ nhanh chóng đạt được giới hạn. Lúc này CPU sẽ lên 100% RAM đạt 100%



[[/Images/Java/NIO/JAVA_NIO_3.jpg|ALT TEXT]]
