# ComplexJs Reference

## Construction
Creating a complex number is simple. For example, to make 5 + 7i use
~~~ javascript
var myComplexNumber = new Complex(5,7);
~~~

## Methods
The toString method:
~~~ javascript
// 5 + 7i
console.log(myComplexNumber.toString());
~~~

Adding a real number:
~~~ javascript
var sub1 = myComplexNumber.addReal(-1);
~~~

Scalar multiplication:
~~~ javascript
var times5 = myComplexNumber.scalarMult(5);
~~~

Integer power:
~~~ javascript
var fourthPower = myComplexNumber.power(4);
~~~

This is named poorly, so this will probably change
Raise a real to a complex power:
~~~ javascript
var c = 3
// 3^(5+7i)
var pow = myComplexNumber.raise_to(c);
~~~

Adding a complex number:
~~~ javascript
var c = new Complex(3,4);
// 8 + 11i
var sum = myComplexNumber.add(c);
~~~

Subtracting a complex number:
~~~ javascript
var c = new Complex(3,4);
// 2 + 3i
var sum = myComplexNumber.subtract(c);
~~~


Multiplication with a complex number:
~~~ javascript
var c = new Complex(3,4);
var multiply = myComplexNumber.multiply(c);
~~~

Division with a complex number:
~~~ javascript
var c = new Complex(3,4);
var divide = myComplexNumber.divide(c);
~~~

Argument:
~~~ javascript
var theta = myComplexNumber.arg();
~~~

Should probably just call the method `abs` or something
Absolute value:
~~~ javascript
var abs = myComplexNumber.magnitude(c);
~~~

And there are others...