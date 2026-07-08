# BT03

Prompt 'Code này có chạy được không?' chỉ kiểm tra cú pháp, không yêu cầu phân tích biên nên AI dễ bỏ qua `null` và danh sách rỗng.

## Prompt mới
Đóng vai QA/Tester. Phân tích mọi trường hợp biên của đoạn code, chỉ rõ nguyên nhân, sửa mã và sinh JUnit test.

```java
public static double calculateAverage(List<Integer> numbers){
 if(numbers==null) throw new IllegalArgumentException();
 if(numbers.isEmpty()) throw new IllegalArgumentException();
 int sum=0; for(int n:numbers) sum+=n;
 return (double)sum/numbers.size();
}
```
