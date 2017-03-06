<pre>
運算式後面打分號(;)將不顯示結果
運算式可用逗號(,)隔開
英文的大小寫代表不同意思

基本的函數 help elfun
sin輸入弧度
(兀=pi)
sind輸入角度

x=0:360;
#X軸角度0到360
y=sind(x);
plot(y)
畫出sin 0到360的圖形

顯示格線 grid on
開根號 sqrt()
絕對值 abs
e exp
清空Commad Windows視窗 clc
清空變數 clear

>> x=0:0.01:40; a1=0.1; y1=sqrt(abs(exp(-pi*x)-cos(x)/sinh(a1)-log(x+a1)));
>> x=0:0.01:40; a2=0.2; y2=sqrt(abs(exp(-pi*x)-cos(x)/sinh(a2)-log(x+a2)));
>> x=0:0.01:40; a3=0.3; y3=sqrt(abs(exp(-pi*x)-cos(x)/sinh(a3)-log(x+a3)));
>> plot(x,y1,x,y2,x,y3)
>> grid on
</pre>