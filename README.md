# PHP engine rewrites

This file is intended to be a list of projects that rewrites the PHP engine in different programming languages. 

The engine must be a distinct project, compared to the official PHP.net engine. 
It should be in a different programming language, though C and PHP are also possible, as long as it is a significant rewrite.
Ideally, it should support the same features as the PHP engine. It is difficult to assess an exact overlap, without missing features, and without added features or bugs. That discrepancy should be minimal, but some level of difference is accepted.

## Implementations

+ **C++**
  + [polarPHP](https://github.com/polarphp/polarphp): Make PHP the language better (让 PHP 语言变得更加美好)
+ **Erlang**
  + [ephp](https://github.com/bragful/ephp): PHP Interpreter pure 100% Erlang. 
+ **Go**
  + [Go](https://baremetalphp.com/): Lightning-fast PHP framework powered by Go. Persistent workers, hot reload, and multi-pool concurrency—without extensions. 
  + [GoPHP]( github.com/MasterZydra/GoPHP): QIQ (Quick Interpreter for Quasi-PHP, /kik/) is an implementation of the PHP language specification written in the Go programming language.
  + [Goro](https://github.com/KarpelesLab/goro): PHP engine implemented in pure Go. Feature-complete for PHP 8.5 language features.
  + [PHPscript](https://github.com/titpetric/phpscript): This is a PHP interpreter written in Go, with a bytecode backend and an HTTP server built in. 
  + [Roadrunner](https://roadrunner.dev/): Modernizing PHP Applications with Golang.
+ **Java**
	+ [Caucho](https://www.caucho.com/resin-3.1/doc/quercus.xtp#IntroductiontoQuercus): 100% Java implementation of the PHP language. 
	+ [GraalPHP](https://github.com/abertschi/graalphp): Use your favorite Java IDE and development tools, and then compile your application ahead-of-time into an executable with GraalVM Native Image
	+ [jphp](https://github.com/jphp-group/jphp): dormant, last updated about six years ago.
+ **Javascript**
  + [uniter PHP](https://phptojs.com/): Run PHP client-side in the browser or in Node.js.
+ **PHP**
	+ `eval()` in PHP: the official engine itself, running a PHP script that runs PHP code. 
+ **Rust**
  + [Phargo](https://github.com/ekinertac/Phargo): A from-scratch, memory-safe PHP engine written in Rust — built the same way the Bun team rewrote Bun in Rust: drive an AI with the original project's own test suite as the oracle, and watch the pass-rate climb in public.
  + [php.rs crate](https://docs.rs/crate/phprs/latest): PHP Interpreter, Compiler, Runtime VM & Package Manager in Rust. This is a Rust crate, so it needs to be compiled first.
  + [php-rust](https://github.com/francescotinti/php-rust): PHP, reimplemented from scratch in Rust. A modern, memory-safe, async-ready PHP 8.5 runtime — driven by observable behavior, not by the internal architecture of the Zend Engine. 
  + [rphp (rphp-lang)](https://github.com/rphp-lang/rphp): PHP, reimplemented from scratch in Rust. A modern, memory-safe, async-ready PHP 8.5 runtime — driven by observable behavior, not by the internal architecture of the Zend Engine. 
  + [rphp (jolicode)](https://github.com/jolicode/rphp): An experimental PHP runtime written in Rust — grown almost entirely through AI-assisted development.
  + [phpl](https://github.com/lineCode/phpl/): A PHP Interpreter in Rust (Work in Progress)
+ **Zig**
  + [zphp](https://nvms.github.io/zphp/): zphp is a PHP runtime written in Zig. It can run PHP scripts, serve HTTP, manage packages, run tests, and format code.
+ **.NET**
  + [PeachPie](https://www.peachpie.io/): a compiler from PHP to .NET IL, not an independent engine (compilation to another runtime).

## Not included

These projects were mentioned and reviewed, though they are not listed above, because they do not meet some inclusion criteria. Since they get requested often, they are listed here for reminder. This might change in the future.

+ [4php](https://github.com/pejman-hkh/4php): This is a public archive.
+ [elephc](https://elephc.dev/): this is an AOT compiler, which compile PHP to binary code. This is not a PHP engine.
+ [FrankenPHP](https://frankenphp.dev/): a **Go** application server that embeds the official PHP engine, so it is not a rewrite of the engine.
+ [HippyVM](https://morepypy.blogspot.com/2012/07/hello-everyone.html): **Python** based PHP interpreted, written with RPython, Python-based.
+ [kphp](https://vkcom.github.io/kphp/): Kphp compiles PHP to C++, which is then compiled to binary.
+ [PH7](github.com/symisc/PH7): This is a public archive.
+ [php2wasm](https://github.com/makalin/php2wasm) : this compiles PHP code to **wasm**. This is not a PHP engine.
+ [roadsend PHP raven](https://github.com/weyrick/roadsend-php-raven): public archive of PHP **C++** engine.
+ [tharzen](https://github.com/tharzen/php-interpreter) PHP in **TypeScript**: archived in March 2023.

# Contributing

This list collects PHP engine rewrites. The PHP engine is also  called the PHP binary, the runtime, or the virtual machine. 

This list was completed with the help of [Alternative Interpreters](https://github.com/gakowalski/alternative-interpreters). 

## Inclusion criteria

+ **Compatible with the engine**: the tool runs PHP code and produces the same result as the official engine, with the minor differences described above. PHP 8.6 is the gauge, but any other version would do.
+ **Distinct from the PHP.net engine**: the tool is not just the official engine.
+ **It is an independent binary**: it is not a compiler or transpiler to another runtime, and it does not embed the official engine.
+ **Written in another programming language**: any language other than PHP is accepted, C included.
+ **Active**: the project should be fairly recent. Dormant projects are not listed.
+ **Moderation**: the project should pass the moderation of the benevolent dictator running this.

## How to contribute

Add one entry to this page with the tool's name, its official URL, and a brief description of the reason of the rewrite.
