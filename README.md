<img src="./assets/tide/ocean.svg" width="100%" alt="Gao · Software developer at 42 Madrid · @Gabri177" />

I came to **42 Madrid** with a bachelor’s in bioengineering and a master’s in epidemiology. Now I build software, from a C++ web server to a tool that explains lab reports in plain language.

[Repositories](https://github.com/Gabri177?tab=repositories) · [Activity](https://github.com/Gabri177#js-contribution-activity) · [LinkedIn](https://www.linkedin.com/in/yuhong-gao-/) · [Email](mailto:gabrillo177@gmail.com)

### Selected projects

[Explore the 42 Madrid collection ↗](https://github.com/Gabri177/42-Madrid)

<p align="center">
  <a href="https://github.com/Gabri177/gforo-backend"><img src="./assets/tide/gforo.svg" width="100%" alt="Gforo · Community forum built with Java 17 and Spring Boot" /></a><br />
  <a href="https://github.com/Gabri177/42-Madrid/tree/main/network/WebServ"><img src="./assets/tide/webserv.svg" width="50%" alt="WebServ · HTTP server in C++" /></a><a href="https://github.com/Gabri177/42-Madrid/tree/main/graphics/Cub3D"><img src="./assets/tide/cub3d.svg" width="50%" alt="Cub3D · A 3D raycasting engine in C" /></a><br />
  <a href="https://github.com/Gabri177/Sec"><img src="./assets/tide/sec.svg" width="50%" alt="Sec · Security labs in Java and Python" /></a><a href="https://github.com/Gabri177/healthReportHelper"><img src="./assets/tide/health.svg" width="50%" alt="Health AI · 滴析 · A lab report reader in TypeScript" /></a>
</p>

<details>
<summary><strong>Follow a GET request through WebServ</strong> · C++ source tour</summary>

<img src="./assets/tide/request.svg" width="100%" alt="Accept the connection, read the bytes, parse the request and send a response." />

1. [Accept a connection](https://github.com/Gabri177/42-Madrid/blob/main/network/WebServ/src/Server.cpp#L59-L187) in the event loop. On macOS we use <code>kqueue</code> and on Linux we use <code>epoll</code>.
2. [Read the socket](https://github.com/Gabri177/42-Madrid/blob/main/network/WebServ/src/RequestHandler.cpp#L21-L46) and collect the incoming bytes in a buffer.
3. [Parse the request](https://github.com/Gabri177/42-Madrid/blob/main/network/WebServ/src/HttpRequest.cpp#L22-L68) into a method, a URL and headers.
4. [Handle GET](https://github.com/Gabri177/42-Madrid/blob/main/network/WebServ/src/HttpResponse.cpp#L194-L319), then [send the response](https://github.com/Gabri177/42-Madrid/blob/main/network/WebServ/src/RequestHandler.cpp#L66-L76) back to the client.

</details>

<details>
<summary><strong>More projects &amp; tools</strong></summary>

- [Gforo backend](https://github.com/Gabri177/gforo-backend) · [Next.js frontend](https://github.com/Gabri177/gforo-frontend) · Start threads, run polls and pool community points to open new boards.
- [Minishell](https://github.com/Gabri177/42-Madrid/tree/main/unix/Minishell) · Parse commands and connect processes with pipes.
- [Philosopher](https://github.com/Gabri177/42-Madrid/tree/main/unix/Philosopher) · Explore how threads share resources.
- [Inception](https://github.com/Gabri177/42-Madrid/tree/main/network/Inception) · Run a multi-service stack with Docker.

| Area | Tools I use |
| --- | --- |
| Systems | C, C++, Bash |
| Web | Java, Spring, JavaScript, TypeScript, Vue, HTML, CSS, Windi CSS |
| Data | Python, MySQL, Redis |
| Workflow | Git, Docker, Vite, Postman, Vim, VS Code, IntelliJ IDEA, Markdown |

</details>

<details>
<summary><strong>中文</strong> · 关于我</summary>

你好，我是 Gao。本科读生物工程，硕士读流行病学，后来在马德里 42 学习软件开发。我喜欢顺着数据走一遍，看看浏览器发出的请求如何变成网页，也想让体检报告里的数字更容易读懂。

我的母语是中文，英语和西班牙语均为 B2。

</details>

<details>
<summary><strong>Español</strong> · Sobre mí</summary>

Soy Gao. Tras graduarme en Bioingeniería y cursar un máster en Epidemiología, aprendí a programar en 42 Madrid. Me gusta seguir el recorrido de los datos, desde que llega una petición al servidor hasta que aparece una página en el navegador. También me interesa hacer más comprensibles los resultados de los análisis clínicos.

Mi lengua materna es el chino. Tengo un nivel B2 de español y de inglés.

</details>
