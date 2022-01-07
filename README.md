<p align="center">
  <a href="https://walidsj.github.io/toolujian/" target="_blank">
    <img src="https://walidsj.github.io/toolujian/img/apel.png" width="92">
    <h1 align="center">Tool Ujian Ganjil</h1>
  </a>
</p>

<p align="center">
  <a href="https://github.com/walidsj/toolujian/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/walidsj/toolujian?style=flat-square"></a>
  <a href="https://github.com/walidsj/toolujian/network"><img alt="GitHub forks" src="https://img.shields.io/github/forks/walidsj/toolujian?style=flat-square"></a>
  <a href="https://github.com/walidsj/toolujian/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/walidsj/toolujian?style=flat-square"></a>
  <a href="https://github.com/walidsj/toolujian/blob/main/LICENSE"><img alt="GitHub license" src="https://img.shields.io/github/license/walidsj/toolujian?style=flat-square"></a>
</p>

## About
This tool has usability for formatting and naming the exam answer sheets or files in accordance with applicable provisions that have been established by the educational institution of [PKN STAN](https://www.linkedin.com/school/politeknik-keuangan-negara-stan/) (State Finance Polytechnic of STAN). By using optimal html and javascript programing language, we finally can produce a simple program like this tool but very useful for student's exam lifes, especially in [campus of PKN STAN](https://pknstan.ac.id).

It uses Cookies as a central userdata storage (instead of using LocalStorage because its simplicity), so it can save user's default exam settings which filled-in by students, even though it doesn't use the server-side renderer at all. Because of its light approach in production, it is suitable for rapid-mass use and requires no strong connection.

##### Table of Contents
* [About](#about)
* [Features](#features)
* [Screenshots](#screenshots)
* [Latest Tool](#latest-tool)
* [License](#license)

In the latest release, this tool includes update with an extensible and more modern javascript framework named Vue.js, replaces the former javascript library JQuery that implemented well before to this tool in the earlier version. That replacement of course didn't cause the application lose its functions because it was properly ported. It also includes a new notification feature using Toastify plugin (3rd party Vue.js plugin).

This tool currently supports Progressive Web App (PWA) so it can be installed via browser application (such as Chrome, Firefox, Opera, UC Browsers, etc) on various types of desktop and mobile OS systems. The PWA plugin (contain service worker and cache management) it uses is PWA Builder plugin which converted from the former plugin called UpUp.js as an alternative. The visual appearance has also been improved to be nicer and aesthetic by changing the navbar, header, and footer.

## Features

* Support Progressive Web App (PWA)
* Save the user's default exam data and settings to Cookies
* Automatic fill session of exam
* Full database of majors, semesters, courses, and exam sessions
* Input validation according to institutional provision and regulation

## Screenshots
![image](https://user-images.githubusercontent.com/50021257/98477190-e6bb4180-2228-11eb-83ca-b9510e919b30.jpg)
![image](https://user-images.githubusercontent.com/50021257/99181832-bb25e300-2763-11eb-8aaa-49b3e0c75698.png)

## Latest Tool

* [Tooluji by Walid (Next.js)](https://uji.vercel.app) - [Github](https://github.com/walidsj/toolujian-next)
* [Tooluji Baru (Create React App)](https://github.com/walidsj/tooluji-baru)

## License

Tool Ujian Ganjil is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
