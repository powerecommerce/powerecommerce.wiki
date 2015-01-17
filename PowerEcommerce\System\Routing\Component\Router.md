```
<?php

include 'vendor/autoload.php';

use PowerEcommerce\System\Data\Collection;
use PowerEcommerce\System\Data\String;
use PowerEcommerce\System\Data\String\Pattern;
use PowerEcommerce\System\Routing\Component\Route;
use PowerEcommerce\System\Routing\Component\Router;
use PowerEcommerce\System\Routing\Component\Service;
use PowerEcommerce\System\Routing\Component\Target;

$target = new Target(
    new String('/handle/')
);

$s1 = new Service(
    new String('\PowerEcommerce\System\Routing\Component\Service'),
    new Collection([
        new String('s1')
    ])
);

$r1 = new Route(
    new Pattern('=route/1=')
);
$r1->attach($s1);

$r2 = new Route(
    new Pattern('=route/2=')
);

$router = new Router(
    new String('router')
);
$router->attach($r1);
$router->attach($r2);

var_dump( //array (size=0)
            //empty
    $router->handle($target)->getValue()
);

$r3 = new Route(
    new Pattern('=/?handle/?=')
);
$subRouter = new Router(
    new String('sub/router')
);
$subRouter->attach($r3);
$router->attach($subRouter);

var_dump(
    /* array (size=1)
          0 =>
            object(PowerEcommerce\System\Routing\Component\Route)[17]
              private 'children' =>
                object(PowerEcommerce\System\Data\Collection)[19]
                  protected 'value' =>
                    array (size=0)
                      ...
                  private 'keys' =>
                    array (size=0)
                      ...
                  private 'position' => int 0
              protected 'value' =>
                object(PowerEcommerce\System\Data\String\Pattern)[18]
                  protected 'value' => string '=/?handle/?=' (length=12)
    */
    $router->handle($target)->getValue()
);
```