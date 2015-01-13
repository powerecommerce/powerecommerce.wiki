```
use \PowerEcommerce\System\Object;
use \PowerEcommerce\System\Data\Integer;
use \PowerEcommerce\System\Data\String;

$obj = new Object('1234');

$obj->isString(); //true
$obj->isInteger(); //false

$obj->getValue(); //string: 1234
$obj->setValue(1234)->getValue(); //integer: 1234
$obj->toString(); //string 1234

$obj->getHashCode(); //1...
$obj->factory()->getHashCode(); //2... 

$obj->getValue(); //integer 1234
$obj->clear()->defaults('nice')->getValue(); //string: nice

$cast = $obj->cast(new String('?')); //String: nice
$cast = $obj->cast(new Integer()); //Exception: String is not an integer

$obj->factory(1); //Object: 1
$obj->factory(new Integer(1)); //Integer: 1
$obj->factory(); //Object: nice
```