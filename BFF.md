### Overview
* BFF full name is Backends For Frontends(Backend that services frontend)
* Front-end developers are responsible for development（Division of duties）
### Architecture
![](http://thyrsi.com/t6/671/1550464080x2890174213.png)
### Scenes
* Multiple terminals（Adaptation，avoid modify single/common api）
* Aggregated API（performance，one action need request multiple api）
### Ohter Advantages
* Mock data
* Accelerated front-end rendering
* Conducive to SEO
* Log、Cache、Security, etc
### Corresponding disadvantages
* Architecture becomes complex
* Enlarge Workload(include development,debug,deploy)
### Question
* Is there an opportunity to introduce BFF in our business scenario ?