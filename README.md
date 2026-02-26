# my-first-app
[カフェホームページ.css](https://github.com/user-attachments/files/25580180/default.css)
/* http://meyerweb.com/eric/tools/css/reset/ 
   v2.0 | 20110126
   License: none (public domain)
*/

html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed, 
figure, figcaption, footer, header, hgroup, 
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
	margin: 0;
	padding: 0;
	border: 0;
	font-size: 100%;
	font: inherit;
	vertical-align: baseline;
}
/* HTML5 display-role reset for older browsers */
article, aside, details, figcaption, figure, 
footer, header, hgroup, menu, nav, section {
	display: block;
}
body {
	line-height: 1;
}
ol, ul {
	list-style: none;
}
blockquote, q {
	quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
	content: '';
	content: none;
}
table {
	border-collapse: collapse;
	border-spacing: 0;
}


body {
    font-family: "Raleway", sans-serif;
    font-optical-sizing: auto;
    font-weight: 200;
    font-style: normal;
  }

.cafe-tabel {
	width: 100%;
}

.image-box {
	position: relative;
	width: 100%;
	aspect-ratio: 3 / 2;
	overflow: hidden;
}

.pricing-img {
	width: 100%;
	height: 100%;
	object-fit: cover;
	display: block;
}

.image-text {
	position: absolute;
	top: 12px;
	left: 12px;
	color: wheat;
	font-size: 16px;
	font-weight: bold;
	background: rgba(0, 0, 0, 55);
	padding: 6px 10px;
	border-radius: 6px;
}

.image-text {
	position: absolute;
	top: 0;
	left: 0;

	position: absolute;
	color: white;
	font-size: clamp(40px, 6vw, 80px);
	font-weight: 800;
	letter-spacing: 0.08em;

	background: rgba(255, 255, 255, 0.08); 
	backdrop-filter: blur(10px) saturate(140%);
	-webkit-backdrop-filter: blur(10px) saturate(140%);

	padding: 12px 26px;
	border-radius: 12px;
}

.image-text.right {
	top: 80%;
	right: 32px;
	left: auto;
	transform: translateY(-50%);

	writing-mode: horizontal-tb;
	text-orientation: sideways-right;
}

@media screen and (max-widht: 768px) {
	.image-text {
		bottom: 16px;
		right: 16px;
		font-size: clamp( 20px, 5vw, 28px);
		line-height: 1.3;
		letter-spacing: 0.05em;
		padding: 10px 16px;
		border-radius: 12px;
		background: rgba(255, 255, 255, 0.12);
		backdrop-filter: blur(6px) saturate(130%);
		-webkit-backdrop-filter: blur(6px) saturate(130%);
	}
}

