As discussed in [the python wiki](https://wiki.python.org/moin/DependencyInjectionPattern), we see that [there are quite a few on PyPi](https://pypi.python.org/pypi?%3Aaction=search&term=dependency+injection). The ones listed below appear to have active userbases and code maintainers.


# Articles

* [Dependency Injection with Pinject](https://blog.pepy.tech/python/patterns/2019/12/21/dependency-injection-with-pinject.html) 

* [Dependency Injection in Python: The Java Guy's Perspective](https://www.reddit.com/r/Python/comments/a7y2ng/dependency_injection_in_python_the_java_guys/)

* [Three Techniques Inversion of Control, in Python](https://www.reddit.com/r/Python/comments/co1hzo/three_techniques_inversion_of_control_in_python/)

* From [this reddit discussion](https://www.reddit.com/r/Python/comments/m9yc35/dependency_injection_and_python/), I found the video [Import as an antipattern - Demystifying Dependency Injection in modern Python](https://www.youtube.com/watch?v=qkGxy4c64Jg)

# Modules

## ETS Lab's [Dependency Injector](http://python-dependency-injector.ets-labs.org/en/stable/)

This is the oldest solution and integrates with their [other offerings](https://ets-labs.org/).

## Injector

* [GitHub](https://github.com/alecthomas/injector)
* [Docs](http://injector.readthedocs.io/en/latest/)

And many thanks to [the maintainer](https://github.com/jstasiak) for his [issue report](https://github.com/metaperl/python-oop/issues/2).

## kink

* [Github](https://github.com/kodemore/kink)
* [Discussion](https://www.reddit.com/r/Python/comments/mzhsnu/dependency_injection_made_simple_in_python/)

### Features

Very novel use of dictionaries creates a global dependency space, requiring you to be careful of name-trampling between dependency containers. Compare with the [encapsulation of dependency containers offered by ETS lab's DI package](https://python-dependency-injector.ets-labs.org/examples/application-multiple-containers.html#application-multiple-containers).

Also uses strings for dictionary keys of the dependency-injection. Compare with dictionaries in [ets-lab's DI package](https://python-dependency-injector.ets-labs.org/) which uses object attributes as dictionary keys of the dependency-injection.

## lagom

Type based, auto-wiring, minimal DI container.
* [discussion](https://www.reddit.com/r/Python/comments/bvx32p/lagom_dependency_injection_container/),
* [Discussion 2](https://www.reddit.com/r/Python/comments/ez8jpg/types_and_dependency_injection_in_python/)
* [git](https://github.com/meadsteve/lagom)

## Dependencies (not the only one)

https://pypi.org/project/dependencies/

## Inject by Ivan Korobkov

* [inject](https://github.com/ivankorobkov/python-inject) 


## Others
* [Simple Injection](https://github.com/BradLewis/simple-injection) 
* [pinject](https://github.com/google/pinject) by Google.
* [enterprython](https://github.com/Dobiasd/enterprython) - Python library providing type-based dependency injection 
* Autowired [github](https://github.com/allrod5/injectable), [discussion](https://www.reddit.com/r/Python/comments/7vwi61/injectable_autowired_decorator_for_di_and_lazy/)
* Serum [github](https://github.com/suned/serum)
* Picobox: [Discussion](https://www.reddit.com/r/Python/comments/7l0yfr/picobox_opinionated_dependency_injection/?utm_content=comments&utm_medium=hot&utm_source=reddit&utm_name=Python), [Docs](http://picobox.readthedocs.com)
* [Siringa](https://github.com/h2non/siringa)
* [Give Me](https://github.com/steinitzu/giveme)
* [ainject](https://github.com/pohmelie/ainject)
* [autowire](https://github.com/Hardtack/Autowire)