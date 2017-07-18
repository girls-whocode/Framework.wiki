A quick function to remove and characters and letters from a string and return only the numbers, commas, and periods.

```PHP
$serialnumber = clean_number('SRV293-26731-853-US170711');
$otherCountries = clean_number('1.542.765,23');
$usCurrency = clean_number('$5,235.95');

echo $serialnumber; # 29326731853170711
echo $otherCountries; # 1.542.765,23
echo $usCurrency; # 5,235.95
```
