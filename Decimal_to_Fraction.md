* [decimal_to_fraction](Decimal_to_Fraction)(num) - A function to convert a whole number with decimal or decimal to a fraction. Currently this is limited to a denominator of 128
```PHP
$dec1 =	decimal_to_fraction(.5);
$dec2 =	decimal_to_fraction(0.25);
$dec3 =	decimal_to_fraction(5.125);
$dec4 =	decimal_to_fraction(126.2578125);

echo $dec1; # 1/2
echo $dec2; # 1/4
echo $dec3; # 5 1/8
echo $dec4; # 126 33/128
echo decimal_to_fraction(0.125); # 1/8
```