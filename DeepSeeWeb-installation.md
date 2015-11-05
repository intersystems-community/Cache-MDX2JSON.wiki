## Installation

1. It is assumed that you already installed MDX2JSON api into mdx2json namespace and it works, if not please refer to [Readme](https://github.com/intersystems-ru/Cache-MDX2JSON) and [Installation Guide](https://github.com/intersystems-ru/Cache-MDX2JSON/wiki/Installation-Guide)
2. Download latest available [release](https://github.com/intersystems-ru/DeepSeeWeb/releases) of DSW (zip file)
3. Unpack it into any empty directory, record `path`
4. In SMP create new web application `/dsweb` with 
  * Name: /dsweb
  * Group By ID: `mdx2json`
  * Allowed Authentication Methods: Unauthenticated, Password, Login Cookie
  * Session Cookie Path: /
  * CSP Files Physical Path: `path`
5. In SMP check and modify if required `/mdx2json` web application
  * Name: /mdx2json
  * Namespace: mdx2json
  * Group By ID: `mdx2json`
  * Allowed Authentication Methods: Password, Login Cookie
  * Session Cookie Path: /
  * Dispatch Class: MDX2JSON.REST
6. Try to open `http://server:port/dsweb/index.html#/login` URL in browser, you'll be prompted to log in