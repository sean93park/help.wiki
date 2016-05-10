## About
* HomePage: http://www.freertos.org/
* Contributed Ports: http://interactive.freertos.org/forums
* Where to start: http://www.freertos.org/FreeRTOS-quick-start-guide.html

## Adding POSIX port

### Inside FreeRTOS

* `xTaskGenericCreate`
  * `main() > vTaskStartScheduler() > xTaskGenericCreate() > pxPortInitialiseStack()`
* `vTaskStartScheduler`
  * creates idle task
  * calls `xPortStartScheduler` to start scheduler

## ETC
### Importing tags

To import `tags` information from the upstream,
```
git checkout tags/V8.2.2
git tag "V8.2.2"
...
git push origin --tags
```

#### another way
```
git tag V9.0.0rc1 refs/remotes/tags/V9.0.0rc1
git tag V9.0.0rc2 refs/remotes/tags/V9.0.0rc2
git push origin --tags
```