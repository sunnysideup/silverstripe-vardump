# Silverstripe vardump module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-vardump.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-vardump)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-vardump/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-vardump/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-vardump/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-vardump?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/vardump/version)](https://packagist.org/packages/sunnysideup/vardump)
[![License](https://poser.pugx.org/sunnysideup/vardump/license)](https://packagist.org/packages/sunnysideup/vardump)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/vardump/d/monthly)](https://packagist.org/packages/sunnysideup/vardump)


## TL;DR

For classes that extend Viewable Data you can do this:

```php
use Sunnysideup\Vardump\Vardump;
class MyClass extends WhateverWithViewableDataAsOneParentClass
{
    public function VardumpMe(string $method)
    {
        return Vardump::inst()->vardumpMe($this->{$method}(), $method, static::class);
    }
}
```


If you have a class that does not extend Viewable data then you can do this:


```php
use Sunnysideup\Vardump\Vardump;
use Sunnysideup\Vardump\DebugTrait;
class MyClass
{
    use DebugTrait;

    //.....
}


```


In the template you can then use:

```ss

$VardumpMe(VariableOrMethod)

```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/vardump
```

### Configuration



In the `_config` folder you will find the `vardump.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `vardump.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
