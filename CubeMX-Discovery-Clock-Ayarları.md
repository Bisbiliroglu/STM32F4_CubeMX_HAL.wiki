CubeMX Discovery kullanımında mikrodenetleyici seçilerek kod oluşturulacaksa Discovery kartında bulunan kristal değerinin girilmesi ve PLL ayarlarının yapılması gerekmektedir. Bunun için;
1. RCC HSE değeri Crystal/Cer.. değeri seçilmelidir. 
![](https://github.com/Bisbiliroglu/STM32F4_CubeMX_HAL/blob/master/Diger/Resimler/RCC1.png)
2.Clock Configuration sekmesinden input değeri 8 girilir ve ardından HSE ve PCLK seçilerek HCLK değeri 168 girilir entera basılır. 
![](https://github.com/Bisbiliroglu/STM32F4_CubeMX_HAL/blob/master/Diger/Resimler/RCC2.png)
3.Sonuç olarak kart çalışma frekansı 168MHz değerine ayarlanmış olur. 