+++
draft = false
date = 2021-02-01T10:58:11+05:30
title = "Simple tips to optimize website performance"
slug = ""
tags = ["web", "performance"]
categories = ["web"]
description = "Small changes that make a web page load faster"
+++

## Use CSS sprites to cut down resource fetches

Every icon on a page is usually a separate request. The browser has to wait for all of them before the page looks complete, so startup time grows with the number of images.

Packing the icons into one sprite sheet turns many image requests into one. Fewer requests, less waiting.

More technical details are on [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Images/Implementing_image_sprites_in_CSS).

## Use HTTP/2 instead of plain HTTP

HTTP/2 uses a binary payload. HTTP/1.1 uses a plaintext one. Binary is faster for the browser to parse, so it can render sooner. HTTP/2 also sends many requests over a single connection, which helps with the icon problem above.

## Compress assets sent over HTTP

This is mostly web server configuration, and most servers can do it. The common algorithms are gzip, bzip2 and brotli, with brotli usually giving the smallest file.

Chrome only accepts brotli over HTTPS, so serve the site over HTTPS to use it.
