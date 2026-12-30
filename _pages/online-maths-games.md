---
layout: default
title: "Online Maths Games: Snakes and Ladders"
description: Play maths snakes and ladders online for free. Practise times tables, number bonds, fractions and more against the computer or with up to four players.
permalink: /online-maths-games/

# ------------------------------------------------------------------
# PLAYING ON DIFFERENT DEVICES
# This is the address of the Firebase database that passes the moves
# from one device to another. It is not a password.
# To switch game codes off, leave nothing between the quotation marks.
game_codes_address: "https://operation-maths-games-default-rtdb.europe-west1.firebasedatabase.app"
# ------------------------------------------------------------------
---
{% assign codes = false %}{% if page.game_codes_address and page.game_codes_address != "" %}{% assign codes = true %}{% endif %}
<style>
/* Every rule here starts with #om-games (or only applies while a game is being played), so nothing else on the site can change. */
#om-games{color-scheme:light;color:#111827;font:16px/1.5 'DM Sans',sans-serif}
/* during a game the hero becomes a slim band with just the button in it */
body.game-on .om-hero{padding:12px 16px!important}body.game-on .om-hero::after,body.game-on .om-hero p{display:none}
body.game-on .om-hero h1{position:absolute;width:1px;height:1px;margin:0;overflow:hidden;clip-path:inset(50%)}body.game-on .om-hero .test-tabs{margin-top:0!important}
@media(max-width:690px){body.game-on .om-hero{padding:8px 10px!important}}
#om-games .two.one{grid-template-columns:1fr}#om-games .keep{font-size:14px;color:var(--grey);text-align:center;text-wrap:balance;margin-top:12px}
#om-games{--blue:#1c75bc;--blue-dark:#155f99;--green:#009444;--purple:#800080;--orange:#f7941e;--orange-dark:#d47c10;--ink:#111827;--mid:#374151;--grey:#6b7280;--line:#e5e7eb;--soft:#f5f6f8;--night:#0f1120}
#om-games *{box-sizing:border-box;min-width:0;margin:0;padding:0}
#om-games [hidden]{display:none!important}
#om-games .play{max-width:1100px;margin:0 auto;padding:28px max(2vw,16px);display:grid;grid-template-columns:minmax(0,1fr) 420px;gap:24px;align-items:start}
body.game-on #om-games .play{padding-top:20px}
#om-games #board{display:block;width:100%;max-width:min(100%,calc(100vh - 190px));min-width:min(100%,300px);margin:0 auto;border:4px solid var(--ink);border-radius:10px;background:#fff}
#om-games #board text{font-family:'DM Sans',sans-serif;font-weight:700}
#om-games .panel{background:#fff;border:1px solid var(--line);border-radius:10px;overflow:hidden}
#om-games fieldset{border:0;border-bottom:1px solid #f3f4f6;padding:1rem 1.5rem}
#om-games legend{float:left;width:100%;font-size:12px;font-weight:700;color:var(--grey);text-transform:uppercase;letter-spacing:.8px;margin-bottom:.5rem}#om-games legend+*{clear:both}
#om-games .chips{display:flex;flex-wrap:wrap;gap:8px}
#om-games .chips label{position:relative;display:grid;place-content:center;text-align:center;min-height:40px;padding:6px 13px;background:#fff;border:1.5px solid var(--line);color:var(--mid);border-radius:6px;font-weight:700;font-size:14px;line-height:1.2;cursor:pointer}
#om-games .chips label:hover{background:var(--line);border-color:#9ca3af}
#om-games .chips input{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%}
#om-games .chips label:has(:checked){background:var(--c,#111827);border-color:var(--c,#111827);color:#fff}
#om-games #kinds{--c:var(--ink)}#om-games #opts{--c:var(--blue)}#om-games #opts fieldset+fieldset{border-top:0;padding-top:.6rem}#om-games #opts fieldset:has(+fieldset){border-bottom:0;padding-bottom:.6rem}#om-games #sizes{--c:var(--green);display:grid;grid-template-columns:repeat(4,1fr)}#om-games #sizes label{padding:6px 2px}#om-games .modes{--c:var(--purple)}#om-games .chips .full{flex-basis:100%;display:flex}
#om-games .chips small{font-size:13px;font-weight:400;display:block}
body.game-keys #om-games .chips label:has(:focus-visible),#om-games :focus-visible:not(.chips input){outline:3px solid var(--blue);outline-offset:2px}
#om-games .foot{padding:1.1rem 1.5rem}
#om-games button{font:700 15px/1.2 'DM Sans',sans-serif;border-radius:6px;cursor:pointer;min-height:44px}
#om-games .game-start,#om-games .game-next{display:block;width:100%;padding:13px;color:#fff;border:0}
#om-games .game-start{background:var(--orange);font-size:16px;letter-spacing:.5px;text-transform:uppercase}#om-games .game-start:hover{background:var(--orange-dark)}
#om-games .game-next{background:var(--blue)}#om-games .game-next:hover{background:var(--blue-dark)}
#om-games .game-start:disabled,#om-games .game-next:disabled{background:#d1d5db;color:var(--mid);cursor:not-allowed}
#om-games .game-menu{display:block;width:100%;margin-top:10px;padding:10px;background:#fff;border:1.5px solid var(--line);color:var(--mid);font-size:14px;text-transform:uppercase;letter-spacing:.4px}#om-games .game-menu:hover{background:var(--soft)}
#om-games .err{color:#dc2626;font-weight:700;margin-bottom:10px}
#om-games #game{padding:1.25rem 1.5rem 1.5rem}
#om-games .seats{display:grid;gap:6px;margin-bottom:16px}
#om-games .seat{display:flex;gap:10px;align-items:center;padding:6px 10px;border-radius:6px;background:var(--soft)}
#om-games .seat.on{background:var(--ink);color:#fff;font-weight:700}
#om-games .seat i{font-style:normal}#om-games .seat span:last-child{margin-left:auto;font-variant-numeric:tabular-nums}
#om-games .chip{width:26px;height:26px;border-radius:50%;border:3px solid #111;flex:none}
#om-games .row{display:flex;gap:14px;align-items:center;margin-bottom:12px}
/* the dice */
#om-games .die{--s:54px;flex:none;display:grid;place-content:center}
#om-games .die svg{display:block;width:var(--s);height:var(--s);overflow:visible;fill:#fff;stroke:var(--ink);stroke-width:3.6;stroke-linejoin:miter}#om-games .die .dot{fill:var(--ink);stroke:none}
/* rolling: the same drawing spins and hops while its spots change */
#om-games .rolling svg{animation:game-tumble .85s cubic-bezier(.25,.5,.4,1)}#om-games .rolling svg>g{opacity:0;animation:game-spots .85s step-end infinite}#om-games .rolling svg>g:nth-of-type(2){animation-delay:-.6375s}#om-games .rolling svg>g:nth-of-type(3){animation-delay:-.425s}#om-games .rolling svg>g:nth-of-type(4){animation-delay:-.2125s}
#om-games .rolling svg{transform-origin:59% 49%}
@keyframes game-tumble{from{transform:rotate(-720deg)}}
@keyframes game-spots{0%{opacity:1}25%,to{opacity:0}}
#om-games .ask{display:block;font-size:36px;line-height:1.15;font-weight:700;letter-spacing:-.5px;text-align:center;margin-bottom:12px}#om-games .ask.long{font-size:23px;letter-spacing:0;text-wrap:balance}
#om-games .ans{display:block;margin:0 auto 12px;font:700 32px/1.2 'DM Sans',sans-serif;text-align:center;width:170px;padding:8px 12px;border:2px solid var(--line);border-radius:8px;color:var(--ink)}#om-games .ans:focus{border-color:var(--blue);outline:none}
#om-games .log{margin-top:12px;padding:10px 12px;border-radius:6px;background:var(--soft)}
#om-games .log.yes{background:#dff3e7}#om-games .log.no{background:#fdebd3}
#om-games h2{font-size:28px;line-height:1.15;color:var(--blue);margin-bottom:8px;text-align:center}#om-games h3{font-size:13px;font-weight:700;color:var(--grey);text-transform:uppercase;letter-spacing:.5px;margin:14px 0 4px}#om-games ul{list-style:none;margin-bottom:14px}#om-games h2+*+ul{text-align:center;margin-top:12px}#om-games h2+ul{text-align:center}#om-games h3+ul{font-weight:700}
#om-games #af{display:grid;grid-template-columns:minmax(90px,130px) 1fr;gap:10px}#om-games #af .ask{grid-column:1/-1;margin:0}#om-games #af .ans{width:100%;margin:0}
/* settings view: small board picture with the options beside it */
#om-games .play.setup{max-width:1000px;grid-template-columns:300px minmax(0,1fr)}
#om-games .setup #board{max-width:300px}#om-games .setup>.panel{grid-column:2;grid-row:1/span 2}#om-games .play.setup{grid-template-rows:auto 1fr}
#om-games .how{background:#fff;border:1px solid var(--line);border-radius:10px;padding:4px 16px}#om-games .how ol{padding-bottom:12px}#om-games .play:not(.setup)>.how{display:none}
#om-games .how summary,#om-games .help summary{cursor:pointer;font-weight:700;font-size:15px;color:var(--mid);list-style:none;display:flex;align-items:center;justify-content:space-between;gap:8px;min-height:40px}#om-games summary::-webkit-details-marker{display:none}#om-games .how summary::after,#om-games .help summary::after{content:'';width:8px;height:8px;border:solid;border-width:0 2px 2px 0;transform:rotate(45deg) translate(-2px,-2px)}#om-games details[open]>summary::after{transform:rotate(-135deg)}#om-games ol{padding-left:20px;font-size:15px;line-height:1.4}#om-games li+li{margin-top:5px}#om-games ol li::marker{font-weight:700;color:var(--blue)}#om-games ul li{margin:0}
#om-games .bar{display:flex;justify-content:space-between;gap:8px;margin-bottom:12px;position:relative}
#om-games .bar button,#om-games .help summary{min-height:38px;padding:6px 14px;background:#fff;border:1.5px solid var(--line);border-radius:6px;font-size:14px;color:var(--mid)}#om-games .bar button:hover,#om-games .help summary:hover{background:var(--soft)}
#om-games .help ol{position:absolute;z-index:4;top:44px;left:0;right:0;background:#fff;border:1px solid var(--line);border-radius:8px;box-shadow:0 8px 24px #0003;padding:14px 16px 14px 36px}
/* while playing, the white panel is exactly as tall as the board or scorecard beside it */
@media(min-width:691px){#om-games .play:not(.setup){align-items:stretch}#om-games .play:not(.setup)>.panel{position:relative;min-height:330px}#om-games .play:not(.setup)>.panel>div:not([hidden]){position:absolute;inset:0;overflow:auto;display:flex;flex-direction:column}#om-games .play:not(.setup) #act{margin:auto 0}#om-games .play:not(.setup) .pic{display:grid}}
#om-games .seat span:nth-child(2){overflow:hidden;text-overflow:ellipsis;white-space:nowrap}#om-games .seat span:last-child{white-space:nowrap}
#om-games .radical{display:inline-flex;align-items:baseline;white-space:nowrap;position:relative;--w:.075em}#om-games .radical svg{align-self:stretch;width:.5em;height:calc(100% - var(--w)/2);margin-top:calc(var(--w)/2);overflow:visible;fill:none;stroke:currentColor;stroke-width:var(--w);stroke-linejoin:round;stroke-linecap:round;flex:none}#om-games .radical span{border-top:var(--w) solid;padding:.22em .08em 0 .06em;line-height:.95}#om-games .radical b{position:absolute;clip-path:inset(50%);width:1px;height:1px;overflow:hidden}#om-games .radical i{font-style:normal;font-size:.45em;line-height:1;position:absolute;left:-.32em;top:.2em}#om-games .radical:has(i){margin-left:.2em}
@media(max-width:1000px){
#om-games .play{grid-template-columns:minmax(0,1fr) minmax(290px,42%);gap:16px;padding-top:18px}#om-games fieldset,#om-games .foot{padding:.8rem 1rem}#om-games #game{padding:1rem}}
@media(max-width:1000px){#om-games .play.setup{grid-template-columns:minmax(0,34%) minmax(0,1fr)}}
/* half a screen: slim the settings so they need little scrolling */
@media(max-width:860px){#om-games #sizes{grid-template-columns:1fr 1fr}#om-games .chips{gap:6px}#om-games .chips label{padding:5px 10px}}
@media(max-width:690px){
#om-games .play{grid-template-columns:minmax(0,1fr);gap:12px;padding-top:12px}body.game-on #om-games .play{padding-top:10px}#om-games .play.setup{grid-template-columns:minmax(0,1fr)}#om-games .play.setup>.panel,#om-games .play.setup>.how{grid-column:auto!important;grid-row:auto!important}#om-games .setup>.how{order:3}#om-games .setup>.pic{width:min(100%,210px);margin:auto}body.game-on #om-games #board{max-width:min(100%,46vh);border-width:3px}#om-games #sizes{grid-template-columns:repeat(4,1fr)}
#om-games .row{margin-bottom:8px}#om-games #game{padding:10px 14px 14px}#om-games .ask{font-size:30px;margin-bottom:8px}#om-games .ask.long{font-size:20px}
#om-games .ans{font-size:24px}}
@media(prefers-reduced-motion:reduce){#om-games .rolling svg,#om-games .rolling svg>g{animation:none}#om-games .rolling svg>g:first-of-type{opacity:1}}
#om-games .where{margin-top:10px;--c:var(--purple)}#om-games .names p{grid-column:1/-1;font-size:14px;color:var(--grey)}
/* game codes */
#om-games .setup>.panel{grid-row:1/span 2}
#om-games .lobby .log,#om-games .lobby .seats{margin:14px 0}#om-games .lobby .seats{grid-template-columns:1fr}#om-games .code{font-size:44px;line-height:1.2;font-weight:700;letter-spacing:4px;text-align:center;white-space:nowrap;border:2px dashed var(--orange);border-radius:10px;padding:10px;margin:6px 0 12px}#om-games .mid{text-align:center;text-wrap:balance}#om-games .inlobby>.how{display:none}
#om-games .two{display:grid;grid-template-columns:1fr 1fr;gap:10px}#om-games .game-start.alt{background:var(--blue)}#om-games .game-start.alt:hover{background:var(--blue-dark)}#om-games .two .game-start{height:52px;padding:4px}
#om-games .join{display:flex;height:52px;border:2px solid var(--blue);border-radius:6px;overflow:hidden;background:#fff}#om-games .join input{flex:1;border:0;outline:0;padding:0 4px 0 10px;font:700 17px 'DM Sans',sans-serif;color:var(--ink);text-transform:uppercase;letter-spacing:1px}#om-games .join input::placeholder{color:#8b929e;text-transform:none;letter-spacing:0;font-weight:500}#om-games .join button{border:0;border-radius:0;background:var(--blue);color:#fff;padding:0 12px;font-size:15px;text-transform:uppercase;letter-spacing:.5px}#om-games .join button:hover{background:var(--blue-dark)}#om-games #jerr{margin-top:10px}
/* in play: every part of the white panel keeps its own fixed place */
#om-games #ingame{padding:1.25rem 1.5rem 1.5rem}#om-games #game{padding:0!important;display:flex;flex-direction:column;flex:1}#om-games #act{flex:1;display:flex;flex-direction:column;justify-content:space-evenly;align-items:center;gap:8px}#om-games #act>*{width:100%}#om-games #act>.die{width:auto}
#om-games #af{display:grid;grid-template-columns:1fr;gap:10px}#om-games #af .ask{height:52px;display:grid;place-content:center;margin:0}#om-games #af .ans{width:180px;margin:0 auto;height:62px;font-size:34px}#om-games #af .ans::placeholder{color:#9ca3af;opacity:1}#om-games #af .ans:disabled{background:var(--soft);color:var(--ink);-webkit-text-fill-color:currentColor;opacity:1}#om-games #af .ans:disabled::placeholder{-webkit-text-fill-color:#9ca3af}#om-games #af .game-next{height:46px;padding:4px}
#om-games #log{height:70px;display:grid;align-content:center;font-size:15px;line-height:1.4;margin-top:12px}#om-games .log.blank{visibility:hidden}
#om-games .bar>#nf{position:absolute;z-index:4;top:44px;left:0;right:0;background:#fff;border:1px solid var(--line);border-radius:8px;box-shadow:0 8px 24px #0003;padding:14px 16px;display:grid;gap:10px}#om-games #nf label{display:flex;gap:10px;align-items:center}#om-games #nf input{flex:1;font:500 16px 'DM Sans',sans-serif;height:42px;padding:4px 12px;border:1.5px solid var(--line);border-radius:6px;color:var(--ink);width:100%}#om-games #nf input:focus{border-color:var(--blue);outline:none}#om-games #nf p{font-size:14px;color:var(--grey)}#om-games #nf button{width:auto;padding:6px 16px}#om-games .game-start.alt:disabled{background:#d1d5db}
#om-games .nm{position:relative;display:inline-grid;place-content:center;width:28px;height:26px;min-height:0;padding:0;flex:none;background:#fff;color:var(--mid);border:1px solid var(--line);border-radius:5px}#om-games .nm::after{content:'';position:absolute;inset:-6px -9px}#om-games .nm:hover{background:var(--line)}
#om-games #act>#roll{width:128px;height:46px;padding:4px;background:var(--ink)}#om-games #act>#roll:hover{background:#374151}#om-games #act>#roll:disabled{background:#d1d5db}#om-games #act>#roll{letter-spacing:.5px}#om-games #act>#roll:focus-visible{outline-color:#9ca3af}#om-games .auto.auto.auto:focus-visible,#om-games .ans.ans.ans:focus{outline:none!important}
#om-games .bar button,#om-games .help summary{white-space:nowrap;padding:6px 12px}
#om-games .bar #nf button{background:var(--blue);border-color:var(--blue);color:#fff;min-height:42px}#om-games .bar #nf button:hover{background:var(--blue-dark)}
#om-games #act{--aw:180px;--gap:11px}#om-games #act #af{gap:var(--gap)}#om-games #af .ask{align-content:end!important}#om-games #af .ask>span{position:relative;top:.21em}#om-games #act #af .ans{width:var(--aw)}#om-games #act #af .game-next{width:var(--aw);margin:0 auto}#om-games #act>.die svg{margin:-7px 0 -3px}
#om-games #af .ask>span{white-space:nowrap}#om-games #af .ask.long{line-height:1.15}#om-games #af .ask.long>span{top:0}#om-games #af .ask.fr>span{top:0}#om-games #af .ask{margin-inline:-5px!important}#om-games #af .ask.fr{height:50px!important}@media(min-width:1180px) and (min-height:890px){#om-games #af .ask.fr{height:61px!important}}@media(max-width:880px) and (min-width:691px){#om-games #af .ask.fr{height:43px!important}#om-games #log.log{line-height:1.15}}#om-games #af .ask.fr:not(.long)>span{font-size:.82em;line-height:1.1}
#om-games .frac{display:inline-flex;flex-direction:column;align-items:center;vertical-align:middle;font-size:.72em;line-height:1.08;margin:0 .15em;letter-spacing:0;position:relative;top:-.06em}#om-games .frac span+i+span{border-top:.09em solid;padding:.04em .08em 0}#om-games .frac span:first-child{padding-bottom:.02em}#om-games .frac i{position:absolute;clip-path:inset(50%)}#om-games .script-l{font-family:"Times New Roman","Liberation Serif",serif;line-height:0}
#om-games .opts{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;height:calc(var(--ah) + var(--gap) + var(--bh));align-items:center}#om-games .opt{height:72px;padding:2px;background:#fff;border:2px solid var(--line);color:var(--ink);font-size:var(--of,20px)}#om-games .opt:hover:enabled{background:#f0f6ff;border-color:var(--blue);color:var(--blue)}#om-games .opt:disabled{cursor:default}#om-games .opt.yes{background:#dff3e7;border-color:var(--green)}#om-games .opt.no{background:#fdebd3;border-color:var(--orange)}
#om-games #act{--ah:48px;--bh:38px}
/* sizes in play. Everything has a fixed height so that it all fits beside the board with four players */
#om-games .play:not(.setup)>.panel{min-height:520px}body.game-on #om-games #board{max-width:min(100%,max(520px,calc(100vh - 190px)))}
body.game-on #om-games .play{grid-template-columns:minmax(0,max(520px,calc(100vh - 190px))) 320px;justify-content:center;gap:14px;padding:16px 12px}body.game-on #om-games #ingame{padding:8px 14px 10px}#om-games .bar{margin-bottom:6px}#om-games .bar button,#om-games .help summary{min-height:34px;padding:4px 12px}
body.game-on #om-games .seats{gap:3px;margin-bottom:4px}body.game-on #om-games .seat{height:40px;padding:0 10px;gap:8px}body.game-on #om-games .many .seat{height:30px}#om-games .seat span:last-child{flex:none}body.game-on #om-games .seat em{display:none}#om-games #af .ask.long{line-height:1.1}body.game-on #om-games .seats .chip{width:22px;height:22px}
#om-games #act{gap:3px}#om-games #act>.die{--s:70px}#om-games #act>#roll{height:36px;min-height:36px}#om-games #af{gap:4px}#om-games #af .ask{height:45px;font-size:37px}#om-games #af .ask.long{height:52px;font-size:22.5px}#om-games #af .ans{height:48px;font-size:26px;padding:2px 4px}#om-games #af .game-next{height:38px;min-height:38px}#om-games #log{height:52px;font-size:14px;line-height:1.25;margin-top:5px;padding:2px 10px}
@media(min-width:930px) and (min-height:770px){body.game-on #om-games .many .seat{height:38px}}
@media(min-width:1180px) and (min-height:890px){#om-games .play:not(.setup)>.panel{min-height:690px}body.game-on #om-games .play{max-width:1240px;grid-template-columns:minmax(0,calc(100vh - 190px)) 390px;gap:24px;padding:20px 24px}body.game-on #om-games #ingame{padding:20px 24px}#om-games .bar{margin-bottom:12px}body.game-on #om-games .seats{gap:5px;margin-bottom:8px}body.game-on #om-games .seat,body.game-on #om-games .many .seat{height:42px}body.game-on #om-games .seats .chip{width:26px;height:26px}body.game-on #om-games .seat em{display:inline}
#om-games #act{gap:6px;--aw:200px;--gap:16px;--ah:60px;--bh:44px;--of:24px}#om-games #act>.die{--s:112px}#om-games #act>#roll{height:44px;min-height:44px}#om-games #af{gap:8px}#om-games #af .ask{height:56px;font-size:44px}#om-games #af .ask.long{height:64px;font-size:27px}#om-games #af .ans{height:60px;font-size:32px}#om-games #af .game-next{height:44px;min-height:44px}#om-games #log{height:68px;font-size:15px;margin-top:8px;padding:4px 12px}}
@media(max-width:880px) and (min-width:691px){body.game-on #om-games .play{grid-template-columns:minmax(0,1fr) 240px;gap:8px;padding:12px 8px}#om-games .play:not(.setup)>.panel{min-height:426px}body.game-on #om-games #board{max-width:min(100%,max(436px,calc(100vh - 190px)))}body.game-on #om-games #ingame{padding:6px 9px 8px}#om-games .bar{gap:4px;margin-bottom:4px}#om-games .bar button,#om-games .help summary{padding:2px 8px;font-size:12.5px;min-height:27px}
body.game-on #om-games .seats{gap:3px;margin-bottom:2px}body.game-on #om-games .seat{height:32px;padding:0 7px;gap:6px;font-size:14px}body.game-on #om-games .many .seat{height:25px}body.game-on #om-games .seats .chip{width:17px;height:17px;border-width:2px}body.game-on #om-games .seat :is(i,em){display:none}#om-games .nm{width:24px;height:22px}
#om-games #act{gap:0;--aw:140px;--gap:8px;--ah:42px;--bh:33px;--of:18px}#om-games #act>.die{--s:64px}#om-games #act>#roll{height:32px;min-height:32px;width:116px;font-size:14px}#om-games #af{gap:3px}#om-games #af .ask{height:39px;font-size:31px}#om-games #af .ask.long{height:42px;font-size:18.5px}#om-games #af .ans{height:42px;font-size:22px;padding:2px;width:130px}#om-games #af .game-next{height:33px;min-height:33px}#om-games #log{height:46px;font-size:12.5px;line-height:1.2;margin-top:3px;padding:0 7px}}
@media(max-width:690px){#om-games .code{font-size:34px}body.game-on #om-games .play{grid-template-columns:minmax(0,1fr);gap:10px;padding:10px 12px}#om-games .play:not(.setup)>.panel{min-height:0}body.game-on #om-games #board{max-width:min(100%,41vh)}body.game-on #om-games .seat,body.game-on #om-games .many .seat{height:34px}#om-games #act>.die{--s:92px}#om-games #log{height:62px}#om-games .bar button,#om-games .help summary{font-size:13px}#om-games .join input{font-size:16px;letter-spacing:0;padding-left:8px}#om-games .join button{padding:0 9px;font-size:14px}}
#om-games .seat em{font-style:normal}#om-games .seat.on .chip{box-shadow:0 0 0 1.5px #fff}
#om-games #quit{margin:auto;border:0;border-radius:10px;padding:24px;width:min(430px,calc(100vw - 32px));text-align:center;color:var(--ink);box-shadow:0 12px 40px #0006}#om-games #quit::backdrop{background:#0f112099}#om-games #quit h2{color:var(--ink);font-size:24px;text-wrap:balance}#om-games #quit p{margin-bottom:4px}#om-games #quit .two{margin-top:18px}#om-games #quit .game-start{text-transform:none;letter-spacing:0}
#om-games .seat small{font-size:inherit}@media(min-width:691px) and (max-width:880px){#om-games .seat small{font-size:11.5px;letter-spacing:-.2px}body.game-on #om-games .seat{gap:5px}}#om-games .tok{transition:opacity .3s}#om-games #af.done{filter:grayscale(1);opacity:.62}
#om-games .log .frac{font-size:.74em;margin:0 .1em;line-height:1.02;font-weight:700}#om-games .log:has(.frac){line-height:1.12!important}
#om-games .chips label{transition:background .12s,color .12s}#om-games .chips:has([type=radio]:checked,[value=mixed]:checked,[value=all]:checked) label:not(:has(:checked)):not(:hover){background:#f3f4f6;border-color:#eceef1;color:#656c79}
#om-games fieldset.next{background:#eef5fb;box-shadow:inset 4px 0 var(--blue)}#om-games fieldset.next legend{color:var(--blue-dark)}
/* the first page: one section under another, spaced like the online tests page, with choices that unlock in order */
#om-games .play.setup{max-width:1190px;gap:20px;padding-block:20px}#om-games .setup .panel fieldset{padding:1.1rem 1.5rem}#om-games .setup legend{margin-bottom:.6rem}#om-games .setup .foot{padding:1.1rem 1.5rem}
#om-games .setup .chips{gap:8px}#om-games .setup .chips label{min-height:38px}#om-games .setup #sizes{grid-template-columns:repeat(4,1fr)}#om-games .setup #sizes label{padding:4px 2px;min-height:42px}#om-games .setup .where{margin-top:8px}#om-games .setup .two .game-start,#om-games .setup .join{height:48px;min-height:48px}
#om-games #opts fieldset+fieldset{padding-top:0!important}#om-games #opts fieldset:has(+fieldset){padding-bottom:.9rem!important}#om-games #opts fieldset.next+fieldset.next{box-shadow:inset 4px 0 var(--blue)}#om-games #opts fieldset.next:not(.next+.next):not(:first-child){padding-top:.5rem!important;margin-top:-.5rem}
#om-games fieldset:disabled{opacity:.6}#om-games fieldset:disabled label,#om-games fieldset:disabled input{cursor:not-allowed}#om-games fieldset:disabled .chips label:not(:has(:checked)):hover{background:#fff;border-color:var(--line)}
@media(min-width:1001px){#om-games .play.setup{grid-template-columns:270px minmax(0,1fr)}#om-games .setup #tabs label{padding-inline:9px}}
@media(max-width:1000px) and (min-width:691px){#om-games .play.setup{grid-template-columns:minmax(0,27%) minmax(0,1fr);gap:12px;padding:14px 10px}#om-games .setup .panel fieldset,#om-games .setup .foot{padding:.9rem 1rem}#om-games .setup .chips{gap:6px}#om-games .setup .chips label{padding-inline:9px;font-size:13.5px;min-height:36px}#om-games .how{padding-inline:12px}}
@media(max-width:690px){#om-games .setup>.pic{width:min(100%,150px)}}
#om-games .game-info{max-width:1190px;margin:10px auto 34px;padding:0 max(2vw,16px);color:var(--mid)}#om-games .game-info h2{text-align:left;font-size:22px;color:var(--ink);margin:26px 0 8px}#om-games .game-info h3{font-size:16px;letter-spacing:0;text-transform:none;color:var(--ink);margin:14px 0 2px}#om-games .game-info p{max-width:75ch}#om-games .game-info p+p{margin-top:8px}#om-games .game-info ul{list-style:disc;padding-left:20px;margin:0;text-align:left;font-weight:400;columns:2;column-gap:40px}#om-games .game-info li{margin:0 0 5px;break-inside:avoid}#om-games .game-info a{color:var(--blue-dark)}body.game-on #om-games .game-info,#om-games #p-snakes:has(.inlobby)~.game-info{display:none}@media(max-width:760px){#om-games .game-info{padding:0 16px}#om-games .game-info ul{columns:1}}
</style>

<section class="om-hero" style="min-height:0; padding: 4rem 2rem 1rem;">
  <h1>Online <em>maths games</em></h1>
  <p>Choose your settings, then start or join a game.<br>Play against the computer or with up to four players.</p>
  <div class="test-tabs" style="margin-top:1.75rem;">
    <button type="button" class="test-tab active" id="snakes-and-ladders">Snakes and ladders</button>
  </div>
</section>

<main>
<div id="om-games">
<section id="p-snakes" aria-label="Snakes and ladders"><div class="play setup" id="play">
<div class="pic"><svg id="board" role="img"></svg></div>
<details class="how"><summary>How to play</summary><ol data-how="snakes"></ol></details>
<div class="panel"><form id="setup">
<fieldset><legend>Questions</legend><div class="chips" id="kinds"></div></fieldset>
<div id="opts"></div>
<fieldset id="fsize"><legend>Board size and rough playing time</legend><div class="chips" id="sizes"></div></fieldset>
<fieldset id="fplay"><legend>Players</legend><div class="chips modes" id="modes"></div><div class="chips modes where" id="where"></div></fieldset>
<div class="foot"><div class="two" id="two"></div><p class="log no" id="jerr" aria-live="polite" hidden></p></div></form>
<div id="ingame" hidden>
<div class="bar"><button id="change">← Menu</button><details class="help" id="hp"><summary>How to play</summary><ol data-how="snakes"></ol></details><form id="nf" hidden></form></div>
<div class="lobby" id="lobby" hidden></div>
<div id="game" hidden><div class="seats" id="seats"></div><div id="act"></div><p id="log" class="log" aria-live="polite"></p></div></div></div>
</div></section>
<section class="game-info">
  <h2>Maths snakes and ladders online</h2>
  <p>Roll the dice, answer a maths question and move your counter if you are right. Climb the ladders, watch out for the snakes and be the first to land on the last square.</p>
  {% comment %} FAY TO CHECK: "It is free and you do not need an account." {% endcomment %}
  {% if codes %}<p>Play against the computer, share one device or use a game code to play on different devices, with up to four players. It is free and you do not need an account.</p>{% else %}<p>Play against the computer or share one device with two, three or four players. It is free and you do not need an account.</p>{% endif %}

  <h2>What can you practise?</h2>
  <ul>
    <li><strong>Times tables and division:</strong> choose one table or several, from 2 to 12</li>
    <li><strong>Number bonds:</strong> to 10, 20 and 100</li>
    <li><strong>Doubling and halving:</strong> doubles to 10 and halves to 20</li>
    <li><strong>Multiplying and dividing:</strong> by 10, 100 and 1,000</li>
    <li><strong>Rounding:</strong> to whole numbers, 10, 100, 1,000, decimal places and significant figures</li>
    <li><strong>Fractions, decimals and percentages:</strong> converting between them</li>
    <li><strong>Fractions of numbers:</strong> from unit fractions to larger numbers</li>
    <li><strong>Metric conversions:</strong> length, mass and capacity</li>
    <li><strong>Powers and roots:</strong> squares, cubes, square roots and cube roots</li>
    <li><strong>Multiples</strong></li>
  </ul>

  <h2>Common questions</h2>
  <h3>What age is the game for?</h3>
  {% comment %} FAY TO CHECK: the key stages and years in this answer. {% endcomment %}
  <p>Most of the questions suit KS2, which is Years 3 to 6. Number bonds, doubles and halves also suit KS1. Significant figures, powers and roots are good practice for KS3.</p>
  <h3>Can two people play?</h3>
  {% if codes %}<p>Yes. Two, three or four players can take turns on the same device. They can also play on their own devices: one player starts a game and gives the code to the others. You can also play on your own against the computer.</p>{% else %}<p>Yes. Two, three or four players can take turns on the same device. You can also play on your own against the computer.</p>{% endif %}
  <h3>How long does a game take?</h3>
  <p>It depends on the board. The smallest takes about 5 minutes and the largest takes about 20 minutes.</p>
  <h3>Will it help with the Year 4 multiplication tables check?</h3>
  <p>Yes, it is a fun way to practise the 2 to 12 times tables. The game is not timed, so try our <a href="{{ site.baseurl }}/online-maths-tests/#times-tables">online maths tests</a> for timed practice too.</p>
{% if codes %}
  <h2 id="game-names">Your name and your game</h2>
  <p>You do not have to type a name. If you do, use your first name or a nickname, never your full name.</p>
  <p>If you play on different devices, your name is only shown to the people in your game. It is deleted when a player leaves the game or when you close the page. We never ask for your email address, age or school.</p>
  <p>If you play against the computer or share one device, everything you type stays on your device.</p>
  <h3>For parents and teachers</h3>
  <p>Games on different devices use Google Firebase to pass the moves from one device to another. The game is stored in Belgium and is deleted when a player leaves. If everyone closes the page without leaving the game, its settings and answers can stay there, but the names are removed. As with any website, Google receives each device’s internet address while it is connected.</p>
{% endif %}
  <h2>More maths practice</h2>
  <p>Try our <a href="{{ site.baseurl }}/online-maths-tests/">online maths tests</a>, <a href="{{ site.baseurl }}/worksheets-times-tables/">times tables worksheets</a> or <a href="{{ site.baseurl }}/sats-question-bank/">SATs question bank</a>.</p>
</section>
<dialog id="quit" aria-labelledby="quitt"><form method="dialog"><h2 id="quitt">Are you sure you want to quit?</h2><p id="quitall">This will end the game for everyone.</p><div class="two"><button value="no" class="game-start alt" autofocus>No, keep playing</button><button value="yes" class="game-start">Yes, quit</button></div></form></dialog>
</div>
</main>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.operationmaths.co.uk/"},
    {"@type": "ListItem", "position": 2, "name": "Online maths games", "item": "https://www.operationmaths.co.uk/online-maths-games/"}
  ]
}
</script>

<script>
{
/* ---------- Shared by all the games ---------- */
const CODES={{ page.game_codes_address | default: '' | strip | jsonify }}; // comes from the top of this file
const root=document.getElementById('om-games'),$=i=>root.querySelector('#'+i),R=n=>Math.floor(Math.random()*n),sum=a=>a.reduce((x,y)=>x+y,0);
const TOK=['#1c75bc','#f7941e','#009444','#800080']; // the four logo colours
const PIPS=[[],[4],[0,8],[0,4,8],[0,2,6,8],[0,2,4,6,8],[0,2,3,5,6,8]];
const still=matchMedia('(prefers-reduced-motion:reduce)').matches,wait=ms=>fast?Promise.resolve():new Promise(r=>setTimeout(r,ms));
const TABLES=[2,3,4,5,6,7,8,9,10,11,12],MODES=[['cpu','Against the computer'],['2','2 players'],['3','3 players'],['4','4 players']];
const blank=()=>({kind:'',tabs:[],o:{},n:0,mode:''}); // the first page opens with nothing chosen
let S={v:7,names:['','','',''],set:blank(),on:null,js:null,g:null}; // on: true for different devices, false for sharing one, null when not chosen
const bn=()=>S.set.n||6; // the picture shows a 6 by 6 board until a size is chosen
let net=null,fast=false; // net: the shared game when a game code is used. fast: catching up without animations
let run=0; // goes up whenever a game is left, so old timers stop
const chip=(type,name,v,l,on)=>`<label><input type="${type}" name="${name}" id="${name}-${v}" value="${v}" ${on?'checked':''}><span>${l}</span></label>`;
const modes=(id,name,mode)=>$(id).innerHTML=MODES.map(([v,l])=>chip('radio',name,v,l,mode===v)).join('');
// tables: [] means none, all eleven means the ALL button is lit instead of each one, as on the tests page
const tables=(tabs,sign)=>{const all=tabs.length===11;if(sign.length>1)sign='×÷';return chip('checkbox','tab','all',sign.length===1?`ALL ${sign} 2 to ${sign} 12`:'ALL 2 to 12',all)+TABLES.map(v=>chip('checkbox','tab',v,(sign?sign+' ':'')+v,!all&&tabs.includes(v))).join('')};
const pickTable=(tabs,v,on)=>v==='all'?(on?[...TABLES]:[]):tabs.length===11?[+v]:on?[...tabs,+v]:tabs.filter(t=>t!==+v);
const count=m=>m==='cpu'?2:+m,isCpu=(m,p)=>m==='cpu'&&p===1,isYou=(m,p)=>m==='cpu'&&p===0;
const name=(m,p)=>isCpu(m,p)?'The computer':S.names[p].trim()||(isYou(m,p)?'You':'Player '+(p+1));
const says=(m,p)=>isYou(m,p)&&!S.names[p].trim(); // true when the sentence should read "You stay", not "Sam stays"
const esc=t=>t.replace(/[&<>"']/g,c=>`&#${c.charCodeAt(0)};`);
// a Change name button sits beside each player on this device, or just beside you in a game with a code
// questions are kept as plain text. {3/4} is a fraction, | starts a new line and l in a unit is a litre. show draws them and flat puts them on one line
const FR='<span class="frac"><span>$1</span><i>/</i><span>$2</span></span>';
const show=t=>esc(t).replace(/\{(\d+)\/(\d+)\}/g,FR).replace(/√(\d+)/g,(_,n)=>surd(n)).replace(/∛(\d+)/g,(_,n)=>surd(n,3)).replace(/ℓ/g,'<span class="script-l">ℓ</span>').replace(/\|/g,'<br>');
const flat=t=>esc(t).replace(/\{(\d+)\/(\d+)\}/g,FR).replace(/ℓ/g,'<span class="script-l">ℓ</span>').replace(/\|/g,' ');
const PEN='<svg viewBox="0 0 16 16" width="15" height="15" aria-hidden="true"><path d="M2.200 13.800l.7-3.500L10.600 2.600a1.500 1.500 0 0 1 2.100 0l.7.7a1.500 1.500 0 0 1 0 2.100L5.700 13.100zM9.200 4l2.800 2.800" fill="none" stroke="currentColor" stroke-width="1.500" stroke-linejoin="round"/></svg>';
const pen=i=>(net?net.seat===i:!isCpu(S.set.mode,i))?`<button type="button" class="nm" data-nm="${i}" title="Change name" aria-label="Change name for player ${i+1}">${PEN}</button>`:'';
document.addEventListener('click',e=>{const b=e.target.closest?.('.nm');if(!b)return;const i=+b.dataset.nm;$('hp').open=false;$('nf').hidden=false;
 $('nf').innerHTML=(net?'<p>Use a first name or nickname, not your full name.</p>':'')+`<label><span class="chip" style="background:${TOK[i]}"></span><input data-i="${i}" maxlength="12" autocomplete="off" aria-label="Name for player ${i+1}" placeholder="${!net&&S.set.mode==='cpu'?'Your name':'Player '+(i+1)}" value="${esc(net?net.nm[net.id]||'':S.names[i])}"><button class="game-next">Save</button></label>`;$('nf').querySelector('input').select()});
$('hp').ontoggle=()=>{if($('hp').open)$('nf').hidden=true};$('nf').onkeydown=e=>{if(e.key==='Escape')$('nf').hidden=true};
$('nf').onsubmit=e=>{e.preventDefault();for(const i of $('nf').querySelectorAll('input')){const v=i.value.trim();if(net){net.nm[net.id]=v;net.mine={[net.id]:v};if(net.live){mem({code:net.code,id:net.id,name:v});save(net,'/nm/'+net.id,v)}}else S.names[i.dataset.i]=v}$('nf').hidden=true;renamed()};
// show new names without losing an answer that is being typed
function renamed(){if(net?.started)S.names=[0,1,2,3].map(i=>net.nm[net.players[i]?.id]||'');const a=$('ans'),v=a&&!a.disabled?a.value:null,f=document.activeElement===a;if(S.g)view();if(v!==null&&$('ans')){$('ans').value=v;if(f)focus('ans')}lobby()}
// the dice is one flat drawing. Before and during a roll it is a cube, with its spots laid onto the top, left and right sides. Afterwards it is just the side it landed on
const dots=v=>PIPS[v].map(i=>`<circle class="dot" cx="${.25+(i%3)*.25}" cy="${.24+Math.floor(i/3)*.26}" r=".1"/>`).join('');
const FRONT='<rect class="front" x="24" y="32" width="52" height="52"/>',SHELL='<path d="M24 84V32L42 14H94V66L76 84Z"/>',EDGE='<path fill="none" d="M76 32L94 14"/>';
const onFront=v=>`<g transform="matrix(52 0 0 52 24 32)">${dots(v)}</g>`;
const spots=([t,v,r])=>`<g>${onFront(v)}<g transform="matrix(52 0 -18 18 42 14)">${dots(t)}</g><g transform="matrix(18 -18 0 52 76 32)">${dots(r)}</g></g>`;
// the last frame of a roll already has the rolled number on the front
const land=v=>{const o=[1,2,3,4,5,6].filter(x=>x!==v&&x!==7-v);return[o[0],v,o[1]]};
const drawn=(v,spin)=>`<svg viewBox="0 0 100 100" aria-hidden="true">${v&&!spin?FRONT+onFront(v):SHELL+FRONT+EDGE+(spin?[[2,6,4],[3,1,5],[6,5,3],land(v)]:[[2,6,4]]).map(spots).join('')}</svg>`;
const die=(v,spin)=>`<div class="die ${spin?'rolling':''}" role="img" aria-label="${v&&!spin?'Dice shows '+v:'Dice'}">${drawn(v,spin)}</div>`,SPIN=still?150:850;
const HOW={snakes:['Click “ROLL”.','Type your answer to the question and click “Check”.','If you are right, your counter moves forward the number on the dice. If you are wrong, it stays where it is.','Your counter appears on the board the first time you get a question right.','If your counter stops at the bottom of a ladder, it climbs up. If it stops on a snake’s head, it slides down.','If you roll a 6 and get the question right, the button changes to “ROLL AGAIN” and you get another go.','To win, land exactly on the last square. If you roll too many, your counter bounces back by the extra squares.']};
root.querySelectorAll('[data-how]').forEach(o=>o.innerHTML=HOW[o.dataset.how].map(t=>`<li>${t}</li>`).join(''));
// the confetti from the online maths tests page
function launchConfetti(){if(still||fast)return;document.querySelector('.confetti')?.remove();const c=document.createElement('canvas');c.className='confetti';c.setAttribute('aria-hidden','true');c.style.cssText='position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:9999';document.body.appendChild(c);
 const x=c.getContext('2d'),W=c.width=innerWidth,H=c.height=innerHeight,cols=['#f94144','#f3722c','#f8961e','#f9c74f','#90be6d','#43aa8b','#577590','#9b5de5','#f15bb5','#00bbf9'],PI=Math.PI,rn=Math.random;
 const piece=left=>{const lo=left?-PI*.85:-PI*.95,hi=left?-PI*.15:-PI*.05,a=lo+rn()*(hi-lo),v=6+rn()*10;return{x:left?0:W,y:H,vx:Math.cos(a)*v,vy:Math.sin(a)*v,w:7+rn()*7,h:4+rn()*5,c:cols[R(cols.length)],r:rn()*PI*2,s:(rn()-.5)*.25,g:.18+rn()*.12}};
 const P=Array.from({length:160},(_,i)=>piece(i<80)),D=4500;let t0;
 const draw=t=>{t0??=t;const e=t-t0;if(e>=D||!c.isConnected)return c.remove();x.clearRect(0,0,W,H);x.globalAlpha=Math.min(1,Math.max(0,1-(e-D*.55)/(D*.45)));
  for(const p of P){p.vy+=p.g;p.x+=p.vx;p.y+=p.vy;p.r+=p.s;x.save();x.translate(p.x,p.y);x.rotate(p.r);x.fillStyle=p.c;x.fillRect(-p.w/2,-p.h/2,p.w,p.h);x.restore()}requestAnimationFrame(draw)};requestAnimationFrame(draw)}
const seats=(id,m,turn,vals)=>{$(id).className='seats '+(vals.length>2?'many':'');$(id).innerHTML=vals.map((s,i)=>`<div class="seat ${i===turn?'on':''}" ${i===turn?'aria-current="true"':''}><span class="chip" style="background:${TOK[i]}"></span><span>${isCpu(m,i)?'Computer':esc(name(m,i))+(net?.seat===i?'<em> (you)</em>':'')}</span>${pen(i)}<span>${s}</span></div>`).join('')};
const note=(id,t,c='')=>{$(id).innerHTML=`<span>${flat(t)}</span>`;$(id).className='log '+(t?c:'blank')};
const wide=()=>innerWidth>690,focus=i=>{const e=$(i);if(!e)return;e.classList.add('auto');e.focus({preventScroll:wide()||i!=='ans'&&i!=='o0'});if(!wide()&&(i==='roll'||i==='ans'||i==='o0'))near(i==='roll'?'roll':'af')};
const near=i=>$(i).scrollIntoView({block:'nearest',behavior:still?'auto':'smooth'});
const top=()=>{if(!wide())scrollTo(0,0)};
// no outline when the game moves the focus itself, but it comes back for anyone using the Tab key
document.addEventListener('pointerdown',()=>document.body.classList.remove('game-keys'));
document.addEventListener('keydown',e=>{if(e.key==='Tab'||e.key.startsWith('Arrow'))document.body.classList.add('game-keys');if(e.key==='Tab')root.querySelectorAll('.auto').forEach(b=>b.classList.remove('auto'))});
// the same typing rules as the tests page: whole numbers or decimals, and commas are ignored
const tidy=v=>v.replace(/[,\s]/g,''),good=v=>/^(\d+\.?\d*|\.\d+)$/.test(v),num=v=>parseFloat(String(v).replace(/,/g,'')),same=(v,q)=>q.c?v===q.a:Math.abs(num(v)-num(q.a))<1e-9;

/* ---------- Snakes and ladders ---------- */
/* rules:start */
// n = squares along each side, k = number of snakes and of ladders
// house rules, easy to change. six: a 6 with a right answer gives another go. finish: what happens when the roll is too high to land on the last square,
// 'bounce' (go to the end and come back by the extra squares), 'stay' (do not move) or 'any' (any roll that reaches the end wins)
const RULES={six:true,finish:'bounce'};
const SIZES=[{n:5,k:2,t:'5 min'},{n:6,k:3,t:'8 min'},{n:8,k:4,t:'12 min'},{n:10,k:6,t:'20 min'}];
const KINDS=[['times','Times tables'],['bonds','Number bonds'],['dh','Double and halve'],['md','× and ÷ by 10, 100, 1000'],['rnd','Rounding'],['fdp','FDP conversions'],['fon','Fractions of numbers'],['mc','Metric conversions'],['pr','Powers and roots'],['mult','Multiples']];
// the same options as the online maths tests page. id is the group's short name, all is the choice that means every one, and one means only one can be picked
const OPTS={
 times:[{id:'op',t:'Operation',one:1,c:[['times','Times tables (×)'],['division','Division (÷)'],['mixed','MIXED (× and ÷)']]}],
 bonds:[{id:'to',t:'Bonds to',one:1,c:[['10','10'],['20','20'],['100','100']]},{id:'bop',t:'Operation',one:1,c:[['addition','Addition (+)'],['subtraction','Subtraction (−)'],['mixed','MIXED (+ and −)']]}],
 dh:[{id:'dh',t:'Type',all:'mixed',c:[['doubles','Doubles to 10'],['halves','Halves to 20'],['mixed','MIXED']]}],
 md:[{id:'md',t:'Type',one:1,c:[['multiply','Multiply'],['divide','Divide'],['mixed','MIXED']]}],
 rnd:[{id:'rw',t:'Round to',all:'mixed',not:'rt',c:[['whole','Nearest whole number'],['10','Nearest 10'],['100','Nearest 100'],['1000','Nearest 1,000'],['mixed','MIXED']]},{id:'rt',t:'Round to',all:'mixed',not:'rw',c:[['dp','Decimal places'],['sf','Significant figures'],['mixed','MIXED']]}],
 fdp:[{id:'fdp',t:'Level',one:1,c:[['basic','Basic'],['tenths','Tenths & hundredths'],['mixed','MIXED']]}],
 fon:[{id:'fon',t:'Level',one:1,c:[['1','Unit fractions'],['2','Proper fractions'],['3','Larger numbers']]}],
 mc:[{id:'mc',t:'Difficulty',one:1,c:[['basic','Basic'],['easier','Easier'],['harder','Harder']]},{id:'mg',t:'Groups',all:'all',c:[['all','All'],['length','Length'],['mass','Mass'],['capacity','Capacity']]}],
 pr:[{id:'pr',t:'Type',all:'mixed',c:[['squares','Squares'],['square-roots','Square roots'],['cubes','Cubes'],['cube-roots','Cube roots'],['mixed','MIXED']]}],
 mult:[]};
const TAB=k=>k==='times'||k==='mult',DEC=['md','rnd','mc'];
const got=(s,id)=>s.o[id]||[],has=(s,id,v)=>{const a=got(s,id),g=Object.values(OPTS).flat().find(g=>g.id===id);return a.includes(v)||!!g.all&&a.includes(g.all)};
// the groups on show: Basic metric conversions has no groups to pick from
const groups=s=>(OPTS[s.kind]||[]).filter(g=>g.id!=='mg'||has(s,'mc','easier')||has(s,'mc','harder'));
const ready=s=>!!s.kind&&(!TAB(s.kind)||s.tabs.length>0)&&(s.kind==='rnd'?got(s,'rw').length+got(s,'rt').length>0:groups(s).every(g=>got(s,g.id).length));
// centre of square s (1 is bottom left, rows zigzag upwards)
const xy=(n,s)=>{const r=Math.floor((s-1)/n),c=(s-1)%n;return[(r%2?n-1-c:c)*100+50,(n-1-r)*100+50]};
const pd=(p,a,b)=>{const dx=b[0]-a[0],dy=b[1]-a[1],t=Math.max(0,Math.min(1,((p[0]-a[0])*dx+(p[1]-a[1])*dy)/(dx*dx+dy*dy)));return Math.hypot(p[0]-a[0]-t*dx,p[1]-a[1]-t*dy)};
const side=(a,b,c)=>Math.sign((b[0]-a[0])*(c[1]-a[1])-(b[1]-a[1])*(c[0]-a[0]));
const gap=(a,b,c,d)=>side(a,b,c)!==side(a,b,d)&&side(c,d,a)!==side(c,d,b)?0:Math.min(pd(a,c,d),pd(b,c,d),pd(c,a,b),pd(d,a,b));
// makes a fresh layout: no shared squares and no snakes or ladders crossing
function layout(n,k){for(let go=0;;go++){const js=[],room=go<40?88:go<200?75:55;
 for(let tries=0;tries<900&&js.length<2*k;tries++){const lo=2+R(n*n-2),hi=2+R(n*n-2),A=xy(n,lo),B=xy(n,hi),rise=(A[1]-B[1])/100;
  if(rise<1||rise>Math.ceil(n*.6)||Math.abs(A[0]-B[0])>300||Math.hypot(A[0]-B[0],A[1]-B[1])<140)continue;
  if(js.some(j=>gap(A,B,xy(n,j.a),xy(n,j.b))<room))continue;
  js.push(js.length%2?{a:hi,b:lo}:{a:lo,b:hi})}
 if(js.length===2*k)return js}}
// every question: q is what is shown, a the answer and f the full fact
const surd=(n,i='')=>`<span class="radical">${i?`<i>${i}</i>`:''}<svg viewBox="0 0 20 40" preserveAspectRatio="none" aria-hidden="true"><path vector-effect="non-scaling-stroke" d="M1 23L5 20L11 38L20 0"/></svg><b>√</b><span>${n}</span></span>`;
const mess=o=>{for(let i=o.length;i>1;){const j=R(i--);[o[i],o[j]]=[o[j],o[i]]}return o};
// takes questions from two sets, with share a of them from the first, as the tests page does
const blend=(A,B,a)=>{const x=mess(A),y=mess(B),o=[];for(let i=0;i<40;i++)o.push(i<40*a?x[i%x.length]:y[i%y.length]);return mess(o)};
const comma=v=>{const [i,d]=String(v).split('.');return i.replace(/\B(?=(\d{3})+$)/g,',')+(d===undefined?'':'.'+d)},trim=v=>String(parseFloat(v.toPrecision(10)));
const PW=[10,100,1000],MDN=[3,7,8,12,15,24,36,45,60,75,90,120,250,400,6,9,18,27,33,48,56,64,81,99,.1,.2,.3,.4,.5,.6,.7,.8,.9,1.2,1.5,2.4,3.6,4.8,.25,.75,2.5,3.5,6.5,7.2,.05,.15,.35];
const MCP={length:[['mm','cm',.1],['cm','mm',10],['cm','m',.01],['m','cm',100],['m','km',.001],['km','m',1000]],mass:[['g','kg',.001],['kg','g',1000]],capacity:[['mℓ','ℓ',.001],['ℓ','mℓ',1000]]};
const upTo10=[2,3,4,5,6,7,8,9,10],thou=[2000,3000,4000,5000,6000,7000,8000,9000];
const MCE={'cm-mm':[2,3,4,5,6,7,8,9,10,15,20,25,50],'mm-cm':[20,30,40,50,60,70,80,90,100,150,200,250,500],'cm-m':[200,300,400,500,600,700,800,900,100,1000],'m-cm':upTo10,'m-km':thou,'km-m':upTo10,'g-kg':thou,'kg-g':upTo10,'mℓ-ℓ':thou,'ℓ-mℓ':upTo10};
const MCH={'cm-mm':[5.3,4.2,2.8,2.9,1.1,4.3,1.71,4.91,9.53,4.57,5.828,3.714,7.348],'mm-cm':[45,29,37,53,23,21,489,199,467,967,6635,5333,1711],'cm-m':[847,570,649,227,487,2291,5803,6925,35203],'m-cm':[2.05,4.98,4.12,7.35,8.81,57.45,36.85,44.89,799.82],'m-km':[2169,3803,9751,5010,3677,3650,3150,2650],'km-m':[9.224,6.863,1.824,5.067,4.935,6.27,8.18,5.17],'g-kg':[5040,9830,5304,8019,6930,2750,2350,4850],'kg-g':[2.773,1.881,2.156,3.811,2.394,7.76,8.67,1.87],'mℓ-ℓ':[9797,5371,6573,2827,5808,4175,2175,4675],'ℓ-mℓ':[1.976,5.995,3.519,2.891,5.861,4.19,6.97,3.69]};
const SFN=[3.404,1.074,9.096,6.596,1.931,9.219,1.088,65.53,64.07,82.15,90.74,17.73,16.28,15.71,979.2,396.6,247.8,220.9,415.8,935.2,205.9,4078,7101,2596,9974,2028,1976,4374,75066,99181,79693,66045,51175,3.456,67891,.588218,.714006,.575198,.479146,.360494,.33562,.41994,.20728,.49354,.78838,.9111,.6627,.8353,.5717,.2199,.004567];
// conversions: every fact gives six questions, each with two wrong choices
const facts=l=>{const o=[],add=(n,d)=>o.push({n,d,p:n*100/d});if(l==='basic')for(const d of [2,4,5,10,100])add(1,d);else{for(let i=1;i<=9;i++)add(i,10);for(let i=1;i<=99;i++)if(i%10)add(i,100)}return o};
const FM={f:f=>`{${f.n}/${f.d}}`,d:f=>trim(f.p/100),p:f=>f.p+'%'},FN={f:'fraction',d:'decimal',p:'percentage'};
const fdp=l=>{const F=facts(l),o=[];for(const f of F)for(const [a,b] of ['fd','fp','df','dp','pf','pd'])o.push({q:`What is ${FM[a](f)} as a ${FN[b]}?`,a:FM[b](f),f:`${FM[a](f)} = ${FM[b](f)}`,get c(){return choices(l,F,f,b)}});return o};
function choices(l,F,f,b){const c=[FM[b](f)],add=p=>{const v=FM[b](p);if(c.length<3&&!c.includes(v))c.push(v)};
 // likely mistakes for tenths and hundredths, such as 0.04 or 0.44 for 40%
 if(l==='tenths'&&b!=='f'){const p=f.p,t=Math.floor(p/10),u=p%10,w=p>=10?t:p*10,k=(t||u)*11;if(w>0&&w<100&&w!==p)add({p:w});const z=k!==p?k:(u?u*11:(t+1)*11);if(z!==p&&z>0&&z<100)add({p:z})}
 mess([...F]).forEach(add);return mess(c)}
function pool(s){const o=[],add=(q,a,f)=>o.push({q:f?q:q+' =',a:String(a),f:f||`${q} = ${a}`}),k=s.kind;
 if(k==='times'){const d=[];for(const t of s.tabs)for(let i=1;i<=12;i++){add(`${t} × ${i}`,t*i);if(i!==t)add(`${i} × ${t}`,i*t);d.push({q:`${t*i} ÷ ${t} =`,a:String(i),f:`${t*i} ÷ ${t} = ${i}`})}
  const op=got(s,'op')[0];return op==='times'?mess(o):op==='division'?mess(d):blend(o,d,.5)}
 if(k==='bonds'){const T=+got(s,'to')[0],d=[],op=got(s,'bop')[0];for(let a=0;a<=T;a++){const b=T-a;add(`${a} + ? = ${T}`,b,`${a} + ${b} = ${T}`);add(`? + ${a} = ${T}`,b,`${b} + ${a} = ${T}`);d.push({q:`${T} − ${a} =`,a:String(b),f:`${T} − ${a} = ${b}`})}
  return op==='addition'?mess(o):op==='subtraction'?mess(d):blend(o,d,.5)}
 if(k==='dh'){if(has(s,'dh','doubles'))for(let n=1;n<=10;n++)add(`Double ${n}`,n*2);if(has(s,'dh','halves'))for(let n=2;n<=20;n+=2)add(`Half of ${n}`,n/2)}
 if(k==='md'){const t=got(s,'md')[0],F=v=>comma(trim(v));for(const n of MDN)for(const p of PW){if(t!=='divide')add(`${F(n)} × ${p}`,F(n*p));if(t!=='multiply')add(`${F(n*p)} ÷ ${p}`,F(n))}}
 if(k==='rnd'){const put=(n,a,w)=>add(`Round ${comma(n)}|${w}`,comma(a),`${comma(n)} ${w} = ${comma(a)}`),up=(n,p)=>Number(Math.round(Number(n+'e'+p))+'e'+-p),whole=got(s,'rw').length;
  if(whole){if(has(s,'rw','whole'))for(const [l,h] of [[1,9],[10,99],[100,999],[1000,9999]])for(let i=0;i<15;i++){const p=10**(1+R(3)),n=+trim(l+R(h-l+1)+(1+R(p-1))/p);put(n,Math.round(n),'to the nearest whole number')}
   for(const [t,z,m,x] of [[10,9990,5,3],[100,99900,50,37],[1000,99000,500,371]])if(has(s,'rw',String(t)))for(let i=0;i<60;i++){let n=R(z)+m;if(n%t===0)n+=x;put(n,Math.round(n/t)*t,`to the nearest ${comma(t)}`)}}
  else{if(has(s,'rt','dp'))for(let d=1;d<=3;d++)for(const [l,h] of [[1,9],[10,99],[100,999]])for(let i=0;i<15;i++){const e=Math.min(2*d+1+R(3-d),5),n=+(l+R(h-l+1)+R(10**e)/10**e).toFixed(e);if((String(n).split('.')[1]||'').length>d)put(n,up(n,d).toFixed(d),`to ${d} decimal place${d>1?'s':''}`)}
   if(has(s,'rt','sf'))for(let d=1;d<=3;d++)for(const n of SFN)put(n,trim(up(n,d-1-Math.floor(Math.log10(n)))),`to ${d} significant figure${d>1?'s':''}`)}}
 if(k==='fdp'){const l=got(s,'fdp')[0];return l==='mixed'?blend(fdp('tenths'),fdp('basic'),.6):mess(fdp(l))}
 if(k==='fon'){const l=got(s,'fon')[0],big=[],go=(o,d,m,N)=>{for(let n=1;n<=N;n++){const x=`{${n}/${d}}`,w=d*m;o.push({q:`${x} ${R(2)?'of':'×'} ${w} =`,a:String(n*m),f:`${x} of ${w} = ${n*m}`})}};
  for(let d=2;d<=12;d++){for(let m=2;m<=12;m++)go(o,d,m,l==='1'?1:d-1);for(let m=10;m<=120;m+=10)go(big,d,m,d-1)}if(l==='3')return blend(big,o,.7)}
 if(k==='mc'){const l=got(s,'mc')[0];if(l==='basic')for(const [a,b,n] of [['cm','mm',10],['m','cm',100],['km','m',1000],['ℓ','mℓ',1000],['kg','g',1000]])add(`1 ${a} = ? ${b}`,n,`1 ${a} = ${n} ${b}`);
  else for(const g in MCP)if(has(s,'mg',g))for(const [a,b,x] of MCP[g])for(const v of (l==='easier'?MCE:MCH)[a+'-'+b]){const w=trim(v*x);add(`${v} ${a} = ? ${b}`,w,`${v} ${a} = ${w} ${b}`)}}
 if(k==='pr'){for(let n=1;n<=12;n++){if(has(s,'pr','squares'))add(`${n}²`,n*n);if(has(s,'pr','square-roots'))add(`√${n*n}`,n)}
  for(const n of [1,2,3,4,5,10]){if(has(s,'pr','cubes'))add(`${n}³`,n**3);if(has(s,'pr','cube-roots'))add(`∛${n**3}`,n)}}
 if(k==='mult')for(const t of s.tabs)for(let i=1;i<12;i++)add(`What is the next|multiple of ${t} after ${i*t}?`,(i+1)*t,`The next multiple of ${t} after ${i*t} is ${(i+1)*t}`);
 return mess(o)}
// a wrong answer a person might really give, for when the computer gets one wrong
function slip(q){if(q.c)return q.c.filter(v=>v!==q.a)[R(2)];const v=num(q.a),k=S.set.kind;if(k==='md'||k==='mc')return trim(v*(R(2)?10:.1));if(k==='rnd'){const d=(q.a.split('.')[1]||'').length;return d?(v+10**-d).toFixed(d):String(v+10**(String(v).match(/0*$/)[0].length))}return String(v+1+R(3))}
/* rules:end */
const mix=(a,b,t)=>[a[0]+(b[0]-a[0])*t,a[1]+(b[1]-a[1])*t,(a[2]??1)+((b[2]??1)-(a[2]??1))*t];
function spine(a,b){const L=Math.hypot(b[0]-a[0],b[1]-a[1]),u=[(b[0]-a[0])/L,(b[1]-a[1])/L],w=Math.max(1,Math.round(L/170)),N=60,P=[];
 for(let i=0;i<=N;i++){const t=i/N,p=mix(a,b,t),s=Math.sin(t*w*2*Math.PI)*17*Math.min(1,t*5,(1-t)*5);P.push([p[0]-u[1]*s,p[1]+u[0]*s])}return P}
const f=v=>v.toFixed(1),path=P=>'M'+P.map(p=>f(p[0])+' '+f(p[1])).join('L');
function snake(a,b,c,c2){const P=spine(a,b),L=[],Q=[];P.forEach((p,i)=>{const q=P[Math.min(i+1,60)],o=P[Math.max(i-1,0)],h=Math.hypot(q[0]-o[0],q[1]-o[1]),w=i<8?13:13*Math.sqrt(1-(i-8)/53)+1,x=-(q[1]-o[1])/h*w,y=(q[0]-o[0])/h*w;L.push([p[0]+x,p[1]+y]);Q.unshift([p[0]-x,p[1]-y])});
 const an=Math.atan2(P[0][1]-P[4][1],P[0][0]-P[4][0])*180/Math.PI;
 return `<path d="${path(L.concat(Q))}Z" fill="${c}" stroke="#111" stroke-width="3" stroke-linejoin="round"/><path d="${path(P.slice(6,50))}" fill="none" stroke="${c2}" stroke-width="7" stroke-dasharray="9 13" stroke-linecap="round"/><g transform="translate(${f(P[0][0])} ${f(P[0][1])}) rotate(${f(an)})"><path d="M20 0h16l8-6m-8 6l8 6" fill="none" stroke="#d6202f" stroke-width="4" stroke-linecap="round"/><ellipse cx="4" rx="25" ry="19" fill="${c}" stroke="#111" stroke-width="3"/><g fill="#fff" stroke="#111" stroke-width="2"><circle cx="9" cy="-10" r="7"/><circle cx="9" cy="10" r="7"/></g><circle cx="11" cy="-10" r="3"/><circle cx="11" cy="10" r="3"/></g>`}
function ladder(a,b){const L=Math.hypot(b[0]-a[0],b[1]-a[1]),u=(b[0]-a[0])/L,v=(b[1]-a[1])/L,w=16;let r='';
 for(let t=14;t<L-6;t+=27)r+=`M${f(a[0]+u*t-v*w)} ${f(a[1]+v*t+u*w)}l${f(2*v*w)} ${f(-2*u*w)}`;
 const d=`M${f(a[0]-v*w)} ${f(a[1]+u*w)}L${f(b[0]-v*w)} ${f(b[1]+u*w)}M${f(a[0]+v*w)} ${f(a[1]-u*w)}L${f(b[0]+v*w)} ${f(b[1]-u*w)}${r}`;
 return `<g fill="none" stroke-linecap="round"><path d="${d}" stroke="#111" stroke-width="13"/><path d="${d}" stroke="#f7941e" stroke-width="7"/></g>`}
function draw(){const n=bn(),W=n*100,b=$('board');b.setAttribute('viewBox',`0 0 ${W} ${W}`);b.setAttribute('aria-label',`Snakes and ladders board with ${n*n} squares`);
 let h=`<clipPath id="edge"><rect width="${W}" height="${W}" rx="${W*.011}"/></clipPath><g clip-path="url(#edge)">`;for(let s=1;s<=n*n;s++){const [x,y]=xy(n,s);
  h+=`<path d="M${x-50} ${y-50}h100v100h-100z" fill="${s%2?'#fff':'#e3eef8'}" stroke="#111" stroke-width="1.5"/>`;}
 let c=0;for(const j of S.js)if(j.b>j.a)h+=ladder(xy(n,j.a),xy(n,j.b));
 for(const j of S.js)if(j.b<j.a)h+=snake(xy(n,j.a),xy(n,j.b),...(c++%2?['#800080','#f7941e']:['#009444','#ffe14d']));
 // numbers go on last so snakes and ladders never hide them
 for(let s=1;s<=n*n;s++){const [x,y]=xy(n,s);h+=`<text x="${x-44}" y="${y-19}" font-size="${s===100?27:n>8?34:27}" fill="#111" stroke="#fff" stroke-width="6" paint-order="stroke" stroke-linejoin="round">${s}</text>`;}
 h+='</g>';const N=S.g?S.g.pos.length:0;
 for(let i=N-1;i>=0;i--)h+=`<g id="t${i}" class="tok" style="opacity:${S.g.pos[i]?1:0}"><circle r="23" fill="#111"/><circle r="18" fill="${TOK[i]}"/></g>`;
 b.innerHTML=h;for(let i=0;i<N;i++)put(i,spot(i,S.g.pos[i]))}
// every player has their own place in each square, set by how many are playing, so counters never overlap or make room.
// each row is the counter size, then a place for each player, worked out to be as large as possible without covering the square's number
const PLACES=[[32,[13,13]],[32,[13,13]],[25,[-22,22],[22,-9]],[22.4,[-24,12],[20,-24],[24,24]],[18,[-29,29],[0,2],[28,-26],[29,29]]];
const spot=(i,s)=>{const [x,y]=xy(S.set.n,s||1),[k,...P]=PLACES[S.g.pos.length];return[x+P[i][0],y+P[i][1],k/23]};
const at=[],put=(i,p)=>{at[i]=p;$('t'+i)?.setAttribute('transform',`translate(${f(p[0])} ${f(p[1])}) scale(${(p[2]??1).toFixed(2)})`)};
async function glide(i,P,ms){if(still||fast){put(i,P[P.length-1]);return wait(120)}const id=run,t0=performance.now();
 for(;;){const t=Math.min(1,(performance.now()-t0)/ms),k=t*(P.length-1),j=Math.min(P.length-2,Math.floor(k));if(id!==run)return;put(i,mix(P[j],P[j+1],k-j));if(t===1)return;await wait(16)}}
function form(){const s=S.set;$('kinds').innerHTML=KINDS.map(([v,l])=>chip('radio','kind',v,l,s.kind===v)).join('');
 $('sizes').innerHTML=SIZES.map(z=>chip('radio','size',z.n,`${z.n} × ${z.n}<small>${z.t}</small>`,s.n===z.n)).join('');modes('modes','mode',s.mode);where();sub()}
const where=()=>{if(!CODES)S.on=false;$('where').hidden=!CODES||!+S.set.mode;$('where').innerHTML=chip('radio','where','code','On different devices',S.on===true)+chip('radio','where','here','Sharing one device',S.on===false)};
// Start game is in colour once everything is chosen. Join a game always is, unless playing against the computer. Clicking Join a game swaps it for the box to type a code
const chosen=()=>{const s=S.set;return !!(ready(s)&&s.n&&s.mode&&(s.mode==='cpu'||S.on!==null))},joinOk=()=>S.set.mode!=='cpu';
let boxOpen=false;
function foot(open=boxOpen){open=boxOpen=open&&joinOk();const typed=$('jc')?.value||'';$('two').className='two '+(CODES?open?'open':'':'one');$('two').innerHTML='<button class="game-start" id="go">Start game</button>'+(!CODES?'':open?'<div class="join"><input id="jc" aria-label="Game code" placeholder="Game code" maxlength="9" autocomplete="off" autocapitalize="characters"><button type="button" id="jgo">Join</button></div>':'<button type="button" class="game-start alt" id="jopen" '+(joinOk()?'':'disabled')+'>Join a game</button>');$('go').disabled=!chosen();
 // the first group with nothing chosen is the one that stands out
 const F=[...root.querySelectorAll('#setup fieldset')],un=e=>e.querySelector('#modes')?!S.set.mode||S.set.mode!=='cpu'&&S.on===null:e.closest('#opts')&&S.set.kind==='rnd'?!ready(S.set):!e.querySelector(':checked'),x=F.find(un);let past=false;F.forEach(e=>{const on=e===x||!!x?.closest('#opts')&&S.set.kind==='rnd'&&!!e.closest('#opts');e.classList.toggle('next',on);e.disabled=past&&!on;past||=e===x});if(open)$('jc').value=typed}
$('two').onclick=e=>{if(e.target.id==='jopen'){foot(true);focus('jc')}if(e.target.id==='jgo')joinGame($('jc').value)};
$('two').onkeydown=e=>{if(e.target.id==='jc'&&e.key==='Enter'){e.preventDefault();joinGame(e.target.value)}};
// only the options that belong to the chosen question type are shown
function sub(){const s=S.set,op=got(s,'op')[0],sign={times:'×',division:'÷',mixed:'× and ÷'}[op]||'';
 $('opts').innerHTML=groups(s).map(g=>`<fieldset><legend>${g.t}</legend><div class="chips" id="g-${g.id}">${g.c.map(([v,l])=>chip(g.one?'radio':'checkbox',g.id,v,l.replace('&','&amp;'),got(s,g.id).includes(v))).join('')}</div></fieldset>`).join('')
 +(TAB(s.kind)?`<fieldset><legend>${s.kind==='mult'?'Multiples of':'Tables'}</legend><div class="chips" id="tabs">${tables(s.tabs,s.kind==='mult'?'':sign)}</div></fieldset>`:'');foot()}
// MIXED or All stands for every choice, and lights up by itself once the others are all picked
function pick(s,g,v,on){const a=got(s,g.id),rest=g.c.filter(c=>c[0]!==g.all).length;let x=g.one?[v]:v===g.all?(on?[v]:[]):on?[...a.filter(p=>p!==g.all),v]:a.filter(p=>p!==v);if(g.all&&x.length===rest&&!x.includes(g.all))x=[g.all];s.o[g.id]=x;if(g.not)s.o[g.not]=[]}
const fresh=()=>S.js=layout(bn(),SIZES.find(z=>z.n===bn()).k);
$('setup').onchange=e=>{if(e.target.id==='jc')return; // typing a code is not a setting
 const s=S.set,{name:nme,value:v,checked:on,id}=e.target;
 if(nme==='kind')s.kind=v;if(nme==='mode'){s.mode=v;where()}if(nme==='where')S.on=v==='code';if(nme==='size'){s.n=+v;fresh();draw()}
 if(nme==='tab')s.tabs=pickTable(s.tabs,v,on);
 const g=(OPTS[s.kind]||[]).find(g=>g.id===nme);if(g)pick(s,g,v,on);
 sub();if(nme==='tab'||g)$(id).focus({preventScroll:true})};
$('setup').onsubmit=e=>{e.preventDefault();if(chosen())online(S.set.mode)?hostGame():start()};
function start(){run++;document.querySelector('.confetti')?.remove();const N=count(S.set.mode);S.g={pos:Array(N).fill(0),ok:Array(N).fill(0),go:Array(N).fill(0),miss:[],deck:[],turn:0,phase:'roll',die:0,q:null,log:'',tone:''};view();draw();scrollTo(0,0);focus('roll')}
function ask(g){if(!g.deck.length)g.deck=pool(S.set);return g.deck.pop()}
const KEEP='omlocal',keep=()=>{try{if(net)return;S.g?sessionStorage.setItem(KEEP,JSON.stringify({...S,g:{...S.g,deck:[]}})):sessionStorage.removeItem(KEEP)}catch{}};
function shell(){const g=S.g;keep();$('setup').hidden=!!(g||net);$('ingame').hidden=!(g||net);$('game').hidden=!g;$('play').classList.toggle('setup',!g);$('play').classList.toggle('inlobby',!!net&&!g);document.body.classList.toggle('game-on',!!g)}
function view(){const g=S.g,m=S.set.mode;shell();if(!g)return;
 const p=g.turn,over=g.phase==='over',c=isCpu(m,p)||!mine(p);seats('seats',m,over?-1:p,g.pos.map(s=>s?`<i>Square </i>${s}`:'<small>Not started</small>'));let h;
 if(over)h=`<h2 id="wint">${says(m,p)?'You win!':esc(name(m,p))+' wins!'}</h2>${again('again')}<ul>${g.ok.map((k,i)=>isCpu(m,i)?'':`<li>${esc(name(m,i))} got ${k} out of ${g.go[i]} right</li>`).join('')}</ul>${g.miss.length?`<h3>Facts to practise</h3><ul>${g.miss.slice(0,8).map(x=>`<li>${show(x)}</li>`).join('')}</ul>`:''}`;
 // the dice, question, answer box and button are always drawn in the same places
 else{const my=g.phase==='ask'&&!c,k=S.set.kind,q=g.q,t=q?q.q:'',ch=k==='fdp';
  h=`${die(g.die,g.spin)}<button type="button" class="game-next" id="roll" aria-label="${g.more?'Roll again':'Roll the dice'}. ${whose(m,p)}" ${g.phase!=='roll'||c?'disabled':''}>${g.more?'ROLL AGAIN':'ROLL'}</button><form id="af" class="${g.phase==='roll'&&q?'done':''}"><label ${ch?'':'for="ans"'} class="ask ${['rnd','fdp','mult'].includes(k)?'long':''} ${k==='fon'?'fr':''}"><span>${show(t)}</span></label>`
   +(ch?`<div class="opts" role="group" aria-label="Choose the answer">${[0,1,2].map(i=>`<button type="button" id="o${i}" class="opt ${q&&g.said!=null?(q.c[i]===q.a?'yes':q.c[i]===g.said?'no':''):''}" data-o="${i}" ${my?'':'disabled'}>${q?show(q.c[i]):'?'}</button>`).join('')}</div>`
   :`<input type="text" class="ans" id="ans" inputmode="${DEC.includes(k)?'decimal':'numeric'}" autocomplete="off" maxlength="9" placeholder="?" ${my?'':'disabled'} value="${esc(g.said??'')}"><button class="game-next" ${my?'':'disabled'}>Check</button>`)+'</form>'}
 $('act').innerHTML=h;fit();say(g)}
// a long question is made just small enough to fit its space, so nothing below it moves
function fit(){const a=root.querySelector('#af .ask');if(!a)return;const s=a.firstChild;s.style.fontSize='';const w=a.clientWidth/s.offsetWidth;if(w<1)s.style.fontSize=parseFloat(getComputedStyle(s).fontSize)*w*.98+'px';if($('ans'))$('ans').style.fontSize=getComputedStyle(s).fontSize}
addEventListener('resize',fit);document.fonts?.ready.then(fit);
const whose=(m,p)=>isCpu(m,p)?'Computer’s turn':isYou(m,p)&&!S.names[0]||net?.seat===p?'Your turn':esc(name(m,p))+'’s turn';
const say=g=>note('log',g.phase==='over'?'':g.log,g.tone);
async function roll(far){const g=S.g,id=run,c=isCpu(S.set.mode,g.turn),q=far?far.q:{...ask(g)},d=far?far.d:1+R(6);if(!far)tell('roll',d,q.q,q.f,q.a,q.c||0);g.phase='busy';g.more=false;
 g.die=d;g.q=null;g.said=null;g.spin=true;g.log='';view();await wait(SPIN);if(id!==run)return;g.spin=false;
 g.q=q;if(!c){g.phase='ask';g.tone='';g.log=far?`${name(S.set.mode,g.turn)} is working it out.`:`Get this right to move ${d} ${d===1?'square':'squares'}.`;view();focus(S.set.kind==='fdp'?'o0':'ans');return}
 g.log='The computer is working it out.';g.tone='';view();await wait(2500);if(id!==run)return;
 // the computer gets about 8 in 10 right, so it can be beaten
 answer(Math.random()<.8?g.q.a:slip(g.q))}
// players only move when the answer is right
async function answer(a,far){if(!far)tell('answer',a);const g=S.g,m=S.set.mode,id=run,p=g.turn,n=S.set.n,ok=same(a,g.q),c=isCpu(m,p);g.phase='busy';g.said=a;g.go[p]++;
 const pre=`${name(m,p)} said ${a}. `;
 if(!ok){const on=g.pos[p]?'on '+g.pos[p]:'off the board';if(!c&&!far&&!g.miss.includes(g.q.f))g.miss.push(g.q.f);g.log=`${pre}Not quite. ${g.q.f}. `;g.log+=g.q.f.includes('{')||g.log.length>68?'':g.log.length>46?`Stays ${on}.`:`${name(m,p)} ${says(m,p)?'stay':'stays'} ${on}.`;g.tone='no';view();await wait(600);if(id===run)next();return}
 g.ok[p]++;const E=n*n,from=g.pos[p],far6=RULES.six&&g.die===6,sum=from+g.die,too=sum>E?RULES.finish:'',road=[];let more='';
 if(too!=='stay')for(let i=from+1;i<=sum;i++){if(i<=E)road.push(i);else if(too==='bounce')road.push(2*E-i)}
 const to=road.length?road[road.length-1]:from,won=()=>g.pos[p]===E;
 // long sums are left out once there is more to say, because the question is still on show above
 const tail=t=>{more+=t;g.log=pre+'Correct!'+(pre.length+g.q.f.length+more.length<64&&!g.q.f.includes('{')?` ${g.q.f}.`:'')+more;say(g)};
 g.log=`${pre}Correct! ${g.q.f}.`;g.tone='yes';view();if(too==='stay')tail(` You need to land exactly on ${E}.`);
 if(!wide()){const b=$('board').getBoundingClientRect();if(b.top<0||b.bottom>innerHeight)near('board')}
 $('board').append($('t'+p));
 // the counter first appears on square 1
 if(!from&&road.length){road.shift();g.pos[p]=1;put(p,spot(p,1));$('t'+p).style.opacity=1;await wait(450);if(id!==run)return}
 for(const q of road){if(too==='bounce'&&q===E-1&&g.pos[p]===E){tail(` Too many, so back to ${to}.`);await wait(450);if(id!==run)return}
  g.pos[p]=q;await glide(p,[at[p],spot(p,q)],450);if(id!==run)return;await wait(40);if(id!==run)return}
 const j=road.length&&to!==from||!from?S.js.find(j=>j.a===to):null;
 if(j){const up=j.b>j.a;tail(up?` Up the ladder to ${j.b}!`:` Down the snake to ${j.b}!`);g.tone=up?'yes':'no';say(g);await wait(700);if(id!==run)return;
  g.pos[p]=j.b;const A=xy(n,j.a),B=xy(n,j.b),z=at[p][2];await glide(p,[at[p],...(up?[A,B]:spine(A,B)).map(q=>[q[0],q[1],z]),spot(p,j.b)],1500);if(id!==run)return}
 if(won()){view();await wait(1500);if(id!==run)return;g.phase='over';view();focus('again');if(!c)launchConfetti();return}
 if(far6)tail(' A 6, so roll again!');view();await wait(600);if(id===run)next(far6)}
async function next(same){const g=S.g;g.more=!!same;if(!same)g.turn=(g.turn+1)%g.pos.length;g.phase='roll';view();if(isCpu(S.set.mode,g.turn)){const id=run;await wait(1400);if(id===run)roll()} // with the pause above, about 2 seconds
 else  focus('roll')}
$('game').onclick=e=>{const g=S.g,i=e.target.id;const o=e.target.closest('[data-o]');if(o&&g.phase==='ask'&&!isCpu(S.set.mode,g.turn)&&mine(g.turn))return answer(g.q.c[+o.dataset.o]);if(i==='roll'&&g.phase==='roll'&&!isCpu(S.set.mode,g.turn))roll();if(i==='again'){fresh();tell('new',S.js);start()}};
$('change').onclick=e=>askLeave();
document.getElementById('snakes-and-ladders').onclick=e=>{e.preventDefault();askLeave()};
$('game').onsubmit=e=>{e.preventDefault();const g=S.g;if(g.phase!=='ask')return;if(!$('ans'))return;const v=tidy($('ans').value);if(!good(v)){g.log='Type your answer as a number.';g.tone='';return say(g)}answer(v)};

/* ---------- Game codes: the same game on different devices ---------- */
// One shared record holds each game: the settings, the names and a numbered list of moves. Every device plays the moves in order.
// Only the player whose turn it is adds to the list. The record is deleted as soon as somebody leaves, and a name is deleted when its device disconnects.
// Firebase is only loaded when somebody starts or joins a game with a code.
const FIREBASE='https://www.gstatic.com/firebasejs/13.5.1/firebase-';
const LET='BCDFGHJKMNPQRSTVWXZ23456789',online=m=>!!S.on&&m!=='cpu',mine=p=>!net||net.seat===p; // no vowels, so codes can't spell words
const LOST='We could not connect. Check your internet and try again.',SHUT='Playing on different devices isn’t working at the moment. You can still choose “Sharing one device”.',NONE='We can’t find a game with that code. Check it and try again.',BEGUN='That game has already started.',FULL='That game is full.';
const box=t=>{$('jerr').textContent=t;$('jerr').hidden=!t};
const mem=v=>{try{v===undefined||(v?sessionStorage.setItem('omgame',JSON.stringify(v)):sessionStorage.removeItem('omgame'));return JSON.parse(sessionStorage.getItem('omgame'))}catch{return null}};
let store=null;
async function shared(){try{store??=await Promise.race([Promise.all([import(FIREBASE+'app.js'),import(FIREBASE+'database.js')]).then(([a,d])=>({...d,root:d.getDatabase(a.initializeApp({databaseURL:CODES},'maths-games'))})),new Promise((_,no)=>setTimeout(no,15000))]);store.goOnline(store.root);return store}catch{return null}}
// gives up after about 25 seconds, not counting time when the device was asleep
const cap=p=>{let i=0,t;return Promise.race([p,new Promise((_,no)=>{t=setInterval(()=>{if(++i>24)no(Error('slow'))},1000)})]).finally(()=>clearInterval(t))};
const denied=e=>/permission/i.test((e?.code||'')+e?.message),at2=(n,p='')=>n.db.ref(n.db.root,'games/'+n.code+p);
const look=async n=>{for(let i=0;;i++)try{return await cap(n.db.get(at2(n)))}catch(e){if(i>2||denied(e)||n!==net)throw e}};
const code=k=>Array.from(crypto.getRandomValues(new Uint32Array(k)),v=>LET[v%27]).join('');
const newNet=o=>net={seat:-1,players:[],ev:[],off:[],started:false,q:Promise.resolve(),nm:{},keep:{set:S.set,names:S.names,js:S.js},...o};
const int=(v,a,b)=>Math.min(b,Math.max(a,Math.round(+v)||a)),read=t=>{try{return JSON.parse(t)}catch{return null}};
// what arrives from another device is checked before it is used
const okSet=x=>{const s={kind:KINDS.some(k=>k[0]===x?.kind)?x.kind:'times',tabs:TABLES.filter(t=>x?.tabs?.includes?.(t)),o:{}};for(const g of OPTS[s.kind])s.o[g.id]=g.c.map(c=>c[0]).filter(v=>x?.o?.[g.id]?.includes?.(v));return ready(s)?s:{kind:'times',tabs:[2],o:{op:['times']}}};
const okJs=js=>(Array.isArray(js)?js:[]).slice(0,12).map(j=>({a:int(j?.a,1,100),b:int(j?.b,1,100)}));
const clean=d=>{const set=read(d.set),ev=[];for(let i=0;d.ev?.[i]!=null;i++){const e=read(d.ev[i]);ev.push(Array.isArray(e)?e:[])}
 return{max:int(d.max,2,4),host:String(d.host),started:d.started===true,ev,players:Object.entries(d.players||{}).filter(([,v])=>v).sort((a,b)=>a[0]-b[0]).map(([k,v])=>({id:String(v),slot:+k})),
  nm:Object.fromEntries(Object.entries(d.nm||{}).map(([k,v])=>[k,String(v).slice(0,12)])),js:okJs(read(d.js)),set:{...okSet(set),n:SIZES.some(z=>z.n===set?.n)?set.n:6}}};
const pname=i=>net.nm[net.players[i]?.id]?.trim()||'Player '+(i+1);
async function hostGame(){box('');const n=newNet({id:code(12),host:true,code:code(6),max:+S.set.mode,wait:true}),me=S.names[0].trim();n.players=[{id:n.id,slot:0}];n.nm[n.id]=me;n.mine={[n.id]:me};n.seat=0;view();lobby();
 const db=await shared();if(n!==net)return;if(!db)return drop(LOST);n.db=db;
 for(let i=0;;i++)try{await cap(db.set(at2(n),{max:n.max,host:n.id,at:db.serverTimestamp(),started:false,set:JSON.stringify(S.set),js:JSON.stringify(S.js),players:{0:n.id},nm:{[n.id]:me}}));break}catch(e){if(n!==net)return;if(!denied(e))return drop(LOST);if(i>1){n.db=null;return drop(SHUT)}n.code=code(6)} // a code already in use is swapped for another
 if(n!==net)return;n.wait=false;live(n);lobby()}
async function joinGame(typed){box('');typed=typed.toUpperCase().replace(/[^A-Z0-9]/g,'');if(typed.length!==6)return box('A game code has 6 letters and numbers.');if([...typed].some(c=>!LET.includes(c)))return box(NONE);
 const n=newNet({id:code(12),code:typed,wait:true}),me=S.names[0].trim();n.nm[n.id]=me;n.mine={[n.id]:me};view();lobby();const db=await shared();if(n!==net)return;if(!db)return drop(LOST);n.db=db;
 try{const s=await look(n);if(n!==net)return;if(!s.exists())return drop(NONE);const no=await sit(n,clean(s.val()));if(n!==net)return;if(no)return drop(no)}catch(e){if(n===net)drop(denied(e)?NONE:LOST);return}
 n.wait=false;live(n);save(n,'/nm/'+n.id,me)}
// take the first free place. Two people can ask for the same one, so if it has just gone, try the next
async function sit(n,d){if(d.started)return BEGUN;for(let i=1;i<d.max;i++){if(d.players.some(p=>p.slot===i))continue;try{await cap(n.db.set(at2(n,'/players/'+i),n.id));n.slot=i;return''}catch(e){if(!denied(e))throw e}}
 const s=await look(n);return!s.exists()?NONE:s.val().started?BEGUN:FULL}
// after a refresh, the same player goes straight back into the same game
async function rejoin(m){const n=newNet({id:m.id,code:m.code,wait:true,mine:{[m.id]:m.name||''}});view();lobby();const db=await shared();if(n!==net)return;if(!db)return drop('');
 try{n.db=db;const s=await look(n);if(n!==net)return;const d=s.exists()&&clean(s.val());n.host=!!d&&d.host===n.id;n.slot=d&&d.players.find(p=>p.id===n.id)?.slot;if(!d||!d.started||n.slot===undefined)return drop('');n.wait=false;live(n)}catch{if(n===net)drop('')}}
function live(n){const db=n.db;n.live=true;mem({code:n.code,id:n.id,name:n.mine[n.id]});
 // asks Firebase to delete this player's name, and their place if the game has not started, when this device disconnects
 n.off.push(db.onValue(db.ref(db.root,'.info/connected'),s=>{if(n!==net||!s.val())return;const gone=p=>db.onDisconnect(at2(n,p)).remove().catch(()=>{});gone('/nm/'+n.id);if(n.slot&&!n.started)gone('/players/'+n.slot)}));
 n.off.push(db.onValue(at2(n),s=>{if(n===net)heard(n,s)},()=>{if(n===net)drop(LOST)}))}
function heard(n,s){if(!s.exists()){if(n.started&&S.g?.phase==='over'){n.dead=true;return view()}return drop(n.started?'Another player has left, so that game has ended.':'That game has been closed.')}
 const d=clean(s.val()),was=JSON.stringify(n.nm);
 // back after a lost connection: put this player's name back
 if(d.nm[n.id]===undefined&&n.mine[n.id]&&d.players.some(p=>p.id===n.id)&&(n.fix=(n.fix||0)+1)<30)n.db.set(at2(n,'/nm/'+n.id),n.mine[n.id]).catch(()=>{});
 n.nm={...n.nm,...d.nm,...n.mine};
 if(!n.started){n.players=d.players;n.seat=d.players.findIndex(p=>p.id===n.id);n.max=d.max;
  if(n.seat<0){if(d.started)return drop(BEGUN);if(!n.sat){n.sat=true;sit(n,d).then(no=>{n.sat=false;if(n!==net)return;if(no)return drop(no);n.db.onDisconnect(at2(n,'/players/'+n.slot)).remove().catch(()=>{});if(n.mine[n.id])save(n,'/nm/'+n.id,n.mine[n.id])}).catch(()=>{if(n===net)drop(LOST)})}return lobby()}
  if(!d.started)return lobby();begin(n,d)}else if(JSON.stringify(n.nm)!==was)renamed();
 const more=d.ev.slice(n.ev.length);if(more.length){n.ev.push(...more);const catchUp=more.length>4;for(const e of more)n.q=n.q.then(async()=>{if(n!==net)return;fast=catchUp;try{await play(e)}finally{fast=false}});if(catchUp)n.q=n.q.then(()=>{if(n===net)(view(),draw())})}}
function begin(n,d){n.started=true;if(n.slot)n.db.onDisconnect(at2(n,'/players/'+n.slot)).cancel().catch(()=>{});S.set={...d.set,mode:String(n.players.length)};S.js=d.js;start();renamed()}
// Firebase sends a change again by itself if the connection drops for a moment
const save=(n,p,v)=>cap(n.db.set(at2(n,p),v)).catch(()=>{if(n===net)drop(LOST)});
const tell=(...e)=>{if(net){net.ev.push(e);save(net,'/ev/'+(net.ev.length-1),JSON.stringify(e))}};
// carry out a move made on another device
async function play([t,a,b,c,w,o]){const T=(v,n=80)=>String(v).slice(0,n);
 if(t==='new'){S.js=okJs(a);return start()}
 if(t==='roll'&&S.g.phase!=='over')return roll({d:int(a,1,6),q:{q:T(b),f:T(c),a:T(w,12),...(Array.isArray(o)&&o.length===3?{c:o.map(v=>T(v,12))}:{})}});
 if(t==='answer'&&S.g.q)return answer(T(a,12),true)}
// leaving: the shared record is deleted, so no names are kept. The connection is closed as well, because the free plan allows 100 at once
function quit(){const n=net;if(!n)return;net=null;fast=false;mem(null);n.off.forEach(f=>f());S.set=n.keep.set;S.names=n.keep.names;S.js=n.keep.js;const db=n.db;if(!db)return;
 const del=p=>db.remove(at2(n,p)).catch(()=>{}),off=p=>db.onDisconnect(at2(n,p)).cancel().catch(()=>{});
 Promise.all(n.host||n.started?[off('/nm/'+n.id),del('')]:n.slot?[off('/nm/'+n.id),off('/players/'+n.slot),del('/nm/'+n.id),del('/players/'+n.slot)]:[]).then(()=>{if(!net)db.goOffline(db.root)})}
function drop(t){leave(true);if(t)foot(true);box(t);if(t)$('jerr').scrollIntoView({block:'nearest'})}
function lobby(){const n=net,o=$('lobby'),on=!!n&&!n.started;o.hidden=!on;if(!on)return;const N=n.players.length,left=n.max-N;
 o.innerHTML=`${n.host?'<h2>Your game code</h2>':'<h2>Joining a game</h2>'}<p class="code" aria-label="Game code ${n.code.split('').join(' ')}">${n.code.slice(0,3)} ${n.code.slice(3)}</p>`
 +(n.host?`<p class="mid">Give this code to the other ${n.max>2?'players':'player'}. They open this page on their own device and click “Join a game” to type it in.</p>`:'')
 +(n.wait?'<p class="log">Connecting…</p>':'')
 +(N?`<div class="seats">${Array.from({length:n.max},(_,i)=>`<div class="seat"><span class="chip" style="background:${i<N?TOK[i]:'#fff'}"></span><span>${i<N?esc(pname(i))+(i===n.seat?' (you)':''):'Waiting for a player'}</span>${i<N&&n.live?pen(i):''}<span></span></div>`).join('')}</div>`:'')
 +(n.host?`<button class="game-start" data-start ${N<2?'disabled':''}>${N<2?'Waiting for players':left?`Start with ${N} players`:'Start game'}</button>`:n.wait?'':`<p class="log">Waiting for ${esc(pname(0))} to start the game.</p>`)
 +'<p class="keep">You can add your first name or a nickname. Only the people in this game can see it, and it is deleted when a player leaves or you close the page.</p>'}
document.addEventListener('click',e=>{const t=e.target.closest?.('button');if(!t||!net)return;
 if('start' in t.dataset&&net.players.length>1&&!net.going){net.going=true;const n=net;save(n,'/started',true)}});
// Menu and the Snakes and ladders button ask before ending a game that is still going
const askLeave=()=>{if(!S.g||S.g.phase==='over'||net?.dead)return leave();$('quitall').hidden=!net;$('quit').showModal()};
$('quit').onclose=()=>{if($('quit').returnValue==='yes')leave();$('quit').returnValue=''};
const again=id=>!net||net.host&&!net.dead?`<button class="game-next" id="${id}" aria-describedby="wint">Play again</button>`:`<p class="log">${net.dead?'This game code has finished. Click Menu to play again.':`Waiting for ${esc(pname(0))} to start another game.`}</p>`;

/* ---------- Starting up ---------- */
function all(){form();view();draw();lobby()}
function leave(keep){if($('quit').open)$('quit').close();quit();if(!keep){S.set=blank();S.on=null;boxOpen=false;fresh()}box('');run++;document.querySelector('.confetti')?.remove();S.g=null;$('nf').hidden=true;all();scrollTo(0,0)}
const boot=()=>{let d;try{d=JSON.parse(sessionStorage.getItem(KEEP))}catch{}if(d?.v===7&&(CODES||!d.on))S=d;if(!S.js)fresh();const back=mem();if(back)S.g=null;
 // a game caught in the middle of a move carries on from a fresh roll
 const g=S.g;if(g){g.spin=false;if(g.phase==='busy'){g.phase=g.pos.includes(S.set.n**2)?'over':'roll';g.q=null;g.said=null}}all();
 if(g?.phase==='roll'&&isCpu(S.set.mode,g.turn))roll();if(back)rejoin(back)};
boot();
}
</script>
