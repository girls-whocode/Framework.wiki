<h1>Clean Number</h1>

* [clean_number](clean_number)('string') - A quick function to remove all non-numeric characters and letters from a string and return only the numeric portion of the string.
```PHP
$serialnumber = clean_number('SRV293-26731-853-US170711');
$otherCountries = clean_number('1.542.765,23');
$usCurrency = clean_number('$5,235.95');

echo $serialnumber; # 29326731853170711
echo $otherCountries; # 1.542.765,23
echo $usCurrency; # 5,235.95
echo clean_number('4f32k91025'); # will output 43291025
```
This function may be used inside of other functions.
```PHP
$data = array('4', 'Pi = 3.1415', '#47312', '$65.32', 'Please return by 2017/11/25');
foreach ($data as $results){
    processData(clean_number($results));
}

function processData($value){
    echo $value."<br />";
}
```
This would output
```
4
3.1415
47312
65.32
20171125
```