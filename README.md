# finding-solutions-of-real-world-maths-problems.2

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SolveLens</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
<script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<style>
:root{--bg:#07090f;--bg2:#0d1117;--card:#121822;--border:#1c2a3a;--fg:#e2e8f0;--muted:#6b829e;--accent:#00c9a7;--accent-g:rgba(0,201,167,.1);--ok:#00d68f;--ok-g:rgba(0,214,143,.08);--no:#ff5c6a;--no-g:rgba(255,92,106,.08)}
*{box-sizing:border-box;margin:0;padding:0}body{font-family:'Space Grotesk',sans-serif;background:var(--bg);color:var(--fg);min-height:100vh}
::-webkit-scrollbar{width:5px}::-webkit-scrollbar-thumb{background:var(--border);border-radius:3px}
.bg-fx{position:fixed;inset:0;z-index:0;pointer-events:none;background:radial-gradient(ellipse 600px 400px at 15% 10%,rgba(0,201,167,.04),transparent),radial-gradient(ellipse 500px 500px at 85% 80%,rgba(0,130,190,.03),transparent)}
.inp{width:100%;background:var(--bg2);border:1.5px solid var(--border);border-radius:10px;padding:14px 18px;color:var(--fg);font-family:'JetBrains Mono',monospace;font-size:15px;outline:none;transition:border .3s,box-shadow .3s;resize:vertical;min-height:50px}
.inp:focus{border-color:var(--accent);box-shadow:0 0 0 3px var(--accent-g)}.inp::placeholder{color:var(--muted);opacity:.5}
.btn{padding:13px 32px;border-radius:10px;font-size:15px;font-weight:600;border:none;cursor:pointer;transition:all .3s;background:linear-gradient(135deg,var(--accent),#00a88a);color:#07090f;box-shadow:0 4px 20px rgba(0,201,167,.25)}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,201,167,.35)}.btn:disabled{opacity:.5;cursor:not-allowed;transform:none}
.chip{padding:6px 14px;border-radius:8px;font-size:12px;font-family:'JetBrains Mono',monospace;border:1px solid var(--border);background:var(--bg2);color:var(--muted);cursor:pointer;transition:all .25s}
.chip:hover{border-color:var(--accent);color:var(--accent);background:var(--accent-g)}
.cat{padding:7px 16px;border-radius:18px;font-size:12px;font-weight:500;border:1px solid var(--border);background:transparent;color:var(--muted);cursor:pointer;transition:all .25s}
.cat:hover{border-color:var(--border);color:var(--fg)}.cat.on{border-color:var(--accent);color:var(--accent);background:var(--accent-g)}
.card{background:var(--card);border:1px solid var(--border);border-radius:14px;overflow:hidden;animation:up .4s ease-out}
@keyframes up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
.step{padding:12px 16px;margin-bottom:6px;border-radius:8px;background:var(--bg2);border-left:3px solid var(--border);font-family:'JetBrains Mono',monospace;font-size:13px;line-height:1.7;white-space:pre-wrap;word-break:break-word}
.step:hover{border-left-color:var(--accent)}
.sn{display:inline-block;width:20px;height:20px;line-height:20px;text-align:center;border-radius:5px;font-size:10px;font-weight:700;background:var(--border);color:var(--fg);margin-right:8px}
.badge{display:inline-flex;align-items:center;gap:4px;padding:3px 10px;border-radius:6px;font-size:11px;font-weight:600}
.b-ok{background:var(--ok-g);color:var(--ok);border:1px solid rgba(0,214,143,.2)}
.b-no{background:var(--no-g);color:var(--no);border:1px solid rgba(255,92,106,.2)}
.toast{position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(70px);padding:11px 22px;border-radius:10px;font-size:13px;background:#1a1020;border:1px solid rgba(255,92,106,.3);color:var(--no);box-shadow:0 8px 30px rgba(0,0,0,.5);z-index:999;transition:transform .4s cubic-bezier(.16,1,.3,1),opacity .4s;opacity:0}
.toast.show{transform:translateX(-50%) translateY(0);opacity:1}
.spinner{width:16px;height:16px;border:2px solid transparent;border-top-color:#07090f;border-radius:50%;animation:sp .6s linear infinite;display:inline-block}
@keyframes sp{to{transform:rotate(360deg)}}
.stitle{font-size:11px;font-weight:600;text-transform:uppercase;letter-spacing:2px;color:var(--muted);margin-bottom:14px;display:flex;align-items:center;gap:8px}
.stitle::after{content:'';flex:1;height:1px;background:var(--border)}
.fl{font-size:12px;font-weight:600;color:var(--muted);margin-bottom:6px;display:flex;align-items:center;gap:6px}
@media(max-width:640px){.cgrid{grid-template-columns:1fr!important}}
@media(prefers-reduced-motion:reduce){*{animation-duration:.01ms!important;transition-duration:.01ms!important}}
</style>
</head>
<body>
<div class="bg-fx"></div>
<div class="relative z-10 min-h-screen flex flex-col">
<header class="py-4 px-5 flex items-center justify-between border-b" style="border-color:var(--border);background:rgba(7,9,15,.85);backdrop-filter:blur(16px)">
<div class="flex items-center gap-3">
<div class="w-8 h-8 rounded-lg flex items-center justify-center" style="background:var(--accent-g);border:1px solid rgba(0,201,167,.2)"><i class="fa-solid fa-microscope" style="color:var(--accent);font-size:14px"></i></div>
<div><h1 class="text-base font-bold tracking-tight">SolveLens</h1><p class="text-xs" style="color:var(--muted);margin-top:-2px">Enter problem + your answer — get exact analysis</p></div>
</div>
</header>
<main class="flex-1 p-4 md:p-6 lg:p-8 max-w-4xl mx-auto w-full">
<section class="mb-4"><div class="fl"><i class="fa-solid fa-pen-ruler" style="font-size:10px"></i> Problem</div><textarea id="pI" class="inp" rows="2" placeholder='e.g. 2x^2 - 5x + 3 = 0   or   sin(pi/6)   or   2/3 + 5/7'></textarea></section>
<section class="mb-5"><div class="fl"><i class="fa-solid fa-pencil" style="font-size:10px"></i> Your Answer <span style="color:var(--muted);font-weight:400;font-size:11px">(leave blank to just see solution)</span></div><input id="aI" class="inp" style="min-height:44px;resize:none" placeholder='e.g. x=1, x=3/2   or   1/2   or   51/21'></section>
<section class="mb-4"><div class="flex flex-wrap gap-2" id="cB"><button class="cat on" data-c="all">All</button><button class="cat" data-c="arith">Arithmetic</button><button class="cat" data-c="algebra">Algebra</button><button class="cat" data-c="calc">Calculus</button><button class="cat" data-c="trig">Trig</button><button class="cat" data-c="factor">Factor</button><button class="cat" data-c="stats">Stats</button></div></section>
<section class="mb-5"><button id="sB" class="btn w-full sm:w-auto"><i class="fa-solid fa-magnifying-glass-chart mr-2"></i>Analyze</button></section>
<section class="mb-7"><div class="stitle">Try These</div><div class="flex flex-wrap gap-2" id="eB"></div></section>
<section id="cS" class="mb-6 hidden"></section>
<section id="sS" class="mb-6 hidden"></section>
<section id="tS" class="mb-6 hidden"><div class="stitle">Step-by-Step Solution</div><div id="tB"></div></section>
</main>
</div>
<div id="toast" class="toast"></div>

<script>
/* === MATH ENGINE === */
function gcd(a,b){a=Math.abs(a);b=Math.abs(b);while(b){[a,b]=[b,a%b]}return a}
function T(l,d){try{return katex.renderToString(l,{throwOnError:false,displayMode:!!d})}catch(e){return l}}
class Fr{constructor(n,d=1){if(d===0)throw 0;if(d<0){n=-n;d=-d}const g=gcd(Math.abs(n),Math.abs(d));this.n=n/g;this.d=d/g}add(o){return new Fr(this.n*o.d+o.n*this.d,this.d*o.d)}sub(o){return new Fr(this.n*o.d-o.n*this.d,this.d*o.d)}mul(o){return new Fr(this.n*o.n,this.d*o.d)}div(o){return new Fr(this.n*o.d,this.d*o.n)}neg(){return new Fr(-this.n,this.d)}z(){return this.n===0}i(){return this.d===1}toN(){return this.n/this.d}toL(){return this.i()?`${this.n}`:`\\frac{${this.n}}{${this.d}}`}toS(){return this.i()?`${this.n}`:`${this.n}/${this.d}`}
sqrt(){if(this.n<0)return null;const sn=Math.sqrt(this.n),sd=Math.sqrt(this.d);if(Number.isInteger(sn)&&Number.isInteger(sd))return{l:new Fr(sn,sd).toL(),ex:true};function ss(n){if(n<=1)return{o:1,i:n};let b=1;for(let i=2;i*i<=n;i++)while(n%(i*i)===0){b*=i;n/=(i*i)}return{o:b,i:n}}const a=ss(this.n),b=ss(this.d),on=a.o*b.i,dn=b.o*a.i,oi=a.i*b.o,ii=b.i*a.o;if(ii===1)return new Fr(on,dn).sqrt();let lt=`\\frac{${on===1?'':on}\\sqrt{${oi}}}{${dn===1?'':dn}\\sqrt{${ii}}}`;if(ii>1){const nn=on*dn*ii,nd=dn*dn*ii,g2=gcd(Math.abs(nn),Math.abs(nd));let fn=nn/g2,fd=nd/g2;const sf=ss(oi*ii),cf=fn*sf.o,g3=gcd(Math.abs(cf),Math.abs(fd)),cn=cf/g3,cd=fd/g3;if(sf.i===1){lt=cd===1?`${cn}`:`\\frac{${cn}}{${cd}}`}else{lt=cd===1?`${cn}\\sqrt{${sf.i}}`:`\\frac{${cn===1?'':cn}\\sqrt{${sf.i}}}{${cd}}`}}return{l:lt,ex:false}}}
const F=(n,d)=>new Fr(n,d);

/* Tokenizer & Parser */
const FN=['sin','cos','tan','asin','acos','atan','sqrt','cbrt','abs','ln','log','exp','sinh','cosh','tanh'];
function tok(s){const t=[];let i=0;while(i<s.length){if(/\s/.test(s[i])){i++;continue}if(/\d/.test(s[i])||(s[i]==='.'&&i+1<s.length&&/\d/.test(s[i+1]))){let n='';while(i<s.length&&/[\d.]/.test(s[i]))n+=s[i++];t.push({t:'N',v:n});continue}if(/[a-zA-Zπ]/.test(s[i])){let w='';while(i<s.length&&/[a-zA-Zπ]/.test(s[i]))w+=s[i++];if(FN.includes(w))t.push({t:'F',v:w});else if(w==='pi'||w==='π')t.push({t:'N',v:'pi'});else if(w==='e'&&(!t.length||'O(-,'.includes(t[t.length-1].t)))t.push({t:'N',v:'e'});else if(w.length===1)t.push({t:'V',v:w});else for(const c of w)t.push({t:'V',v:c});continue}if('()^+-*/,='.includes(s[i])){t.push({t:s[i]===','?',':s[i]});i++;continue}throw new Error(`Unexpected: '${s[i]}'`)}t.push({t:'E'});return t}
class P{constructor(t){this.t=t;this.p=0}pk(){return this.t[this.p]}eat(tp){const c=this.t[this.p];if(tp&&c.t!==tp)throw new Error(`Expected ${tp}`);this.p++;return c}expr(){if(this.pk().t==='O'&&(this.pk().v==='+'||this.pk().v==='-')){const o=this.eat().v,e=this.expr();return o==='-'?{t:'u',o:'-',a:e}:e}let l=this.term();while(this.pk().t==='O'&&(this.pk().v==='+'||this.pk().v==='-')){const o=this.eat().v;l={t:'b',o,l,r:this.term()}}return l}term(){let l=this.pow();while(this.pk().t==='O'&&(this.pk().v==='*'||this.pk().v==='/')){const o=this.eat().v;l={t:'b',o,l,r:this.pow()}}return l}pow(){let b=this.unary();if(this.pk().t==='O'&&this.pk().v==='^'){this.eat();b={t:'b',o:'^',l:b,r:this.unary()}}return b}unary(){if(this.pk().t==='O'&&(this.pk().v==='+'||this.pk().v==='-')){const o=this.eat().v,a=this.unary();return o==='-'?{t:'u',o:'-',a}:a}return this.prim()}prim(){const c=this.pk();if(c.t==='N'){this.eat();return{t:'n',v:c.v}}if(c.t==='V'){this.eat();return{t:'v',n:c.v}}if(c.t==='('){this.eat();const e=this.expr();this.eat(')');return e}if(c.t==='F'){this.eat();this.eat('(');const a=[this.expr()];while(this.pk().t==='?'){this.eat();a.push(this.expr())}this.eat(')');return{t:'f',n:c.v,a}}throw new Error(`Unexpected: ${c.t}`)}}
function parse(s){return new P(tok(s)).expr()}

/* AST to LaTeX */
function a2l(n){if(!n)return'';switch(n.t){case'n':return n.v==='pi'?'\\pi':n.v==='e'?'e':n.v;case'v':return n.n;case'u':if(n.o==='-'){const i=a2l(n.a);return(n.a.t==='b'||n.a.t==='u')?`-(${i})`:`-${i}`}return a2l(n.a);case'b':{const l=a2l(n.l),r=a2l(n.r),pl=n.l.t==='b'&&pr(n.l.o)<pr(n.o),prr=n.r.t==='b'&&pr(n.r.o)<=pr(n.o),ls=pl?`(${l})`:l,rs=prr?`(${r})`:r;if(n.o==='^')return`${n.l.t==='b'?`(${l})`:l}^{${r}}`;if(n.o==='*'&&n.l.t==='n'&&n.r.t==='v')return`${ls}${rs}`;return`${ls} ${n.o} ${rs}`}case'f':{const a=n.a.map(x=>a2l(x)).join(', ');if(n.n==='sqrt')return`\\sqrt{${a}}`;if(n.n==='cbrt')return`\\sqrt[3]{${a}}`;if(n.n==='ln')return`\\ln(${a})`;if(n.n==='log')return`\\log(${a})`;return`\\${n.n}(${a})`}default:return''}}
function pr(o){return o==='+'||o==='-'?1:o==='*'||o==='/'?2:3}
function cv(n,s=new Set()){if(!n)return s;if(n.t==='v')s.add(n.n);if(n.l)cv(n.l,s);if(n.r)cv(n.r,s);if(n.a)n.a.forEach(x=>cv(x,s));return s}

/* Evaluate */
function evN(n,v={}){switch(n.t){case'n':return n.v==='pi'?Math.PI:n.v==='e'?Math.E:parseFloat(n.v);case'v':if(v[n.n]!==undefined)return v[n.n];throw new Error(`Undefined: ${n.n}`);case'u':return n.o==='-'?-evN(n.a,v):evN(n.a,v);case'b':{const l=evN(n.l,v),r=evN(n.r,v);return l+r*(0)+({'+':r,'-':-r,'*':l*r-l-l,'/':l/r-l+1,'^':Math.pow(l,r)}['+']||0)+(n.o==='+'?r:n.o==='-'?-r:n.o==='*'?l*r-l-l:n.o==='/'?l/r-l+1:Math.pow(l,r))}case'f':{const a=n.a.map(x=>evN(x,v));return{sin:Math.sin,cos:Math.cos,tan:Math.tan,asin:Math.asin,acos:Math.acos,atan:Math.atan,sqrt:Math.sqrt,cbrt:Math.cbrt,abs:Math.abs,ln:Math.log,log:Math.log10,exp:Math.exp,sinh:Math.sinh,cosh:Math.cosh,tanh:Math.tanh}[n.n](...a)}}}
// Fixed eval
function evN2(n,v={}){switch(n.t){case'n':return n.v==='pi'?Math.PI:n.v==='e'?Math.E:parseFloat(n.v);case'v':if(v[n.n]!==undefined)return v[n.n];throw'undef';case'u':return n.o==='-'?-evN2(n.a,v):evN2(n.a,v);case'b':{const l=evN2(n.l,v),r=evN2(n.r,v);if(n.o==='+')return l+r;if(n.o==='-')return l-r;if(n.o==='*')return l*r;if(n.o==='/')return l/r;if(n.o==='^')return Math.pow(l,r)}case'f':{const a=n.a.map(x=>evN2(x,v));const m={sin:Math.sin,cos:Math.cos,tan:Math.tan,asin:Math.asin,acos:Math.acos,atan:Math.atan,sqrt:Math.sqrt,cbrt:Math.cbrt,abs:Math.abs,ln:Math.log,log:Math.log10,exp:Math.exp,sinh:Math.sinh,cosh:Math.cosh,tanh:Math.tanh};return m[n.n](...a)}}}

/* Exact fraction eval */
function exE(n){switch(n.t){case'n':if(n.v==='pi'||n.v==='e')return null;if(n.v.includes('.')){const p=n.v.split('.');return F(parseInt(p[0]+(p[1]||'')),Math.pow(10,p[1]?.length||0))}return F(parseInt(n.v));case'u':if(n.o==='-')return exE(n.a)?.neg();return exE(n.a);case'b':{const l=exE(n.l),r=exE(n.r);if(!l||!r)return null;if(n.o==='+')return l.add(r);if(n.o==='-')return l.sub(r);if(n.o==='*')return l.mul(r);if(n.o==='/')return l.div(r);if(n.o==='^'){if(!r.i())return null;const p=r.n;if(p===0)return F(1);let res=F(1);if(p>0){for(let i=0;i<p;i++)res=res.mul(l);return res}const pos=F(l.d,l.n);for(let i=0;i<-p;i++)res=res.mul(pos);return res}}case'f':return null;default:return null}}

/* Polynomial */
function exP(n,v){if(!n)return null;switch(n.t){case'n':if(n.v==='pi'||n.v==='e'||n.v.includes('.'))return null;return{0:F(parseInt(n.v))};case'v':return n.n===v?{1:F(1)}:null;case'u':if(n.o!=='-')return null;const p=exP(n.a,v);if(!p)return null;for(const k in p)p[k]=p[k].neg();return p;case'b':{if(n.o==='+'){const l=exP(n.l,v),r=exP(n.r,v);if(!l||!r)return null;const res={...l};for(const k in r)res[k]=res[k]?res[k].add(r[k]):r[k];return res}if(n.o==='-'){const l=exP(n.l,v),r=exP(n.r,v);if(!l||!r)return null;const res={...l};for(const k in r){const ng=r[k].neg();res[k]=res[k]?res[k].add(ng):ng}return res}if(n.o==='*'){const l=exP(n.l,v),r=exP(n.r,v);if(!l||!r)return null;const res={};for(const k1 in l)for(const k2 in r){const d=+k1+ +k2,pr=l[k1].mul(r[k2]);res[d]=res[d]?res[d].add(pr):pr}return res}if(n.o==='^'){if(n.l.t==='v'&&n.l.n===v){const ep=exP(n.r,v);if(!ep||Object.keys(ep).length!==1||!ep[0]?.i()||ep[0].n<0)return null;return{[ep[0].n]:F(1)}}return null}return null}default:return null}}
function pd(p){return Math.max(...Object.keys(p).map(Number))}
function p2l(p,v='x'){const d=pd(p);let s=[];for(let i=d;i>=0;i--){if(!p[i]||p[i].z())continue;const c=p[i];let t;if(i===0)t=c.toL();else if(i===1)t=(c.n===1&&c.d===1)?v:(c.n===-1&&c.d===1)?`-${v}`:`${c.toL()}${v}`;else t=(c.n===1&&c.d===1)?`${v}^{${i}}`:(c.n===-1&&c.d===1)?`-${v}^{${i}}`:`${c.toL()}${v}^{${i}}`;if(!s.length)s.push(t);else if(t.startsWith('-'))s.push(` - ${t.slice(1)}`);else s.push(` + ${t}`)}return s.join('')||'0'}

/* Solvers */
function sLin(a,b){if(a.z())return b.z()?{tp:'inf',tx:'All real numbers'}:{tp:'none',tx:'No solution'};const x=b.neg().div(a);return{tp:'one',val:x,l:`x=${x.toL()}`,d:`x=${x.toS()}`,ex:true}}
function sQuad(a,b,c){if(a.z())return sLin(b,c);const disc=b.mul(b).sub(a.mul(c).mul(F(4)));const st=[`a=${T(a.toL())}, b=${T(b.toL())}, c=${T(c.toL())}`,`\\Delta=${T(b.toL())}^2-4\\cdot${T(a.toL())}\\cdot${T(c.toL())}=${T(disc.toL())}`];
if(disc.n>0){const si=disc.sqrt(),dn=a.mul(F(2)),bn=b.neg();
if(si.ex){const sd=F(si.l.includes('frac')?1:1,1);let x1,x2;try{x1=bn.sub(new Fr(1,1)).div(dn)}catch(e){}const sv=si.l;st.push(`\\Delta>0: Two real roots`,`x=\\frac{-b\\pm\\sqrt{\\Delta}}{2a}=\\frac{${bn.toL()}\\pm${sv}}{${dn.toL()}}`);return{tp:'quad',ex:si.ex,sol:[{l:`x_1=\\frac{${bn.toL()}-${sv}}{${dn.toL()}`,d:`x1=(${bn.toS()}-${sv})/${dn.toS()}`},{l:`x_2=\\frac{${bn.toL()}+${sv}}{${dn.toL()}`,d:`x2=(${bn.toS()}+${sv})/${dn.toS()}`}],st}}
else{st.push(`\\Delta>0: Irrational roots`,`x=\\frac{${bn.toL()}\\pm${si.l}}{${dn.toL()}}`);return{tp:'quad',ex:false,irr:true,sol:[{l:`x_1=\\frac{${bn.toL()}-${si.l}}{${dn.toL()}`},{l:`x_2=\\frac{${bn.toL()}+${si.l}}{${dn.toL()}`}],st}}}
if(disc.n===0){const x=bn.div(dn);st.push(`\\Delta=0: Repeated root`,`x=\\frac{-b}{2a}=${T(x.toL())}`);return{tp:'one',ex:true,val:x,l:`x=${x.toL()}`,d:`x=${x.toS()}`,st}}
const ad=disc.neg(),si=ad.sqrt(),dn=a.mul(F(2)),bn=b.neg(),rp=bn.div(dn);st.push(`\\Delta<0: Complex roots`);return{tp:'cplx',ex:false,sol:[{l:`x_1=${rp.toL()}+\\frac{${si.l}}{${dn.toL()}}i`},{l:`x_2=${rp.toL()}-\\frac{${si.l}}{${dn.toL()}}i`}],st}}

function numS(ast,vn){const h=1e-8,f=x=>{try{return evN2(ast,{[vn]:x})}catch{return NaN}},df=x=>(f(x+h)-f(x-h))/(2*h),roots=new Set();
for(let x=-20;x<=20;x+=.5){const y1=f(x),y2=f(x+.5);if(isNaN(y1)||isNaN(y2)||!isFinite(y1))continue;if(y1*y2<=0){let xi=x+.25;for(let i=0;i<200;i++){const fx=f(xi),dx=df(xi);if(Math.abs(dx)<1e-15)break;xi=xi-fx/dx}const r=ric(xi);if(Math.abs(f(r))<1e-4)roots.add(r.toPrecision(10))}}
return[...roots].map(r=>parseFloat(r))}
function ric(x){for(let d=-6;d<=6;d++){const c=Math.round(x*Math.pow(10,d))/Math.pow(10,d);if(Math.abs(x-c)<1e-9)return c}return x}
function gf(n){if(!n)return[0];n=Math.abs(n);const s=new Set();for(let i=1;i*i<=n;i++)if(n%i===0){s.add(i);s.add(n/i)}return[...s].sort((a,b)=>a-b)}

/* Factor */
function facP(poly,vn){const d=pd(poly),lc=poly[d]||F(0),cc=poly[0]||F(0);if(!lc.i()||!cc.i())return{f:p2l(poly,vn)};
const pfs=gf(Math.abs(cc.n)),qfs=gf(Math.abs(lc.n)),cands=new Set();for(const p of pfs)for(const q of qfs){cands.add(F(p,q));cands.add(F(-p,q))}
const found=[];let rem={...poly};for(const r of cands){if(found.length>=d)break;let val=F(0);for(const k in rem){let t=rem[k];for(let i=0;i<+k;i++)t=t.mul(r);val=val.add(t)}if(val.z()){found.push(r);const np={};const dg=pd(rem);let carry=F(0);for(let i=dg;i>=1;i--){const c=rem[i]||F(0);np[i-1]=carry.add(c);carry=np[i-1].mul(r)}rem=np}}
if(found.length){const lcs=(lc.n!==1||lc.d!==1)?lc.toL():'';const facs=found.map(r=>{const rn=r.neg();if(rn.d===1)return rn.n===1?vn:rn.n===-1?`(-${vn})`:`(${vn}+${-rn.n})`;return`(${vn}+${rn.toL()})`});let fl=lcs+facs.join('');const rd=pd(rem);if(rd>0)fl+=p2l(rem,vn);return{f:fl,roots:found}}
return{f:p2l(poly,vn)}}

/* Derivative */
function dv(n,v){if(!n)return null;switch(n.t){case'n':return{t:'n',v:'0'};case'v':return n.n===v?{t:'n',v:'1'}:{t:'n',v:'0'};case'u':return n.o==='-'?{t:'u',o:'-',a:dv(n.a,v)}:dv(n.a,v);
case'b':{const dl=dv(n.l,v),dr=dv(n.r,v);if(n.o==='+')return{t:'b',o:'+',l:dl,r:dr};if(n.o==='-')return{t:'b',o:'-',l:dl,r:dr};if(n.o==='*')return{t:'b',o:'+',l:{t:'b',o:'*',l:dl,r:n.r},r:{t:'b',o:'*',l:n.l,r:dr}};if(n.o==='/')return{t:'b',o:'/',l:{t:'b',o:'-',l:{t:'b',o:'*',l:dl,r:n.r},r:{t:'b',o:'*',l:n.l,r:dr}},r:{t:'b',o:'^',l:n.r,r:{t:'n',v:'2'}}};if(n.o==='^'){if(!cv(n.r).size)return{t:'b',o:'*',l:{t:'b',o:'*',l:n.r,r:{t:'b',o:'^',l:n.l,r:{t:'b',o:'-',l:n.r,r:{t:'n',v:'1'}}}},r:dl};return{t:'b',o:'*',l:n,r:{t:'b',o:'+',l:{t:'b',o:'*',l:dr,r:{t:'f',n:'ln',a:[n.l]}},r:{t:'b',o:'*',l:n.r,r:{t:'b',o:'/',l:dl,r:n.l}}}}}return null}
case'f':{const a=n.a,da=a.map(x=>dv(x,v));const m={sin:{f:'cos',chain:true},cos:{f:'sin',neg:true},tan:{div:true},sqrt:{div2:true},cbrt:{div3:true},ln:{div:true},log:{divlog:true},exp:{self:true},asin:{sqrt1:true},acos:{sqrt1:true,neg:true},atan:{plus1:true},sinh:{f:'cosh',chain:true},cosh:{f:'sinh',chain:true},tanh:{self:true,neg:true}};const c=m[n.n];if(!c)throw new Error(`Cannot diff ${n.n}`);
if(c.chain)return{t:'b',o:'*',l:c.neg?{t:'u',o:'-',a:{t:'f',n:c.f,a}}:{t:'f',n:c.f,a},r:da[0]};
if(c.div)return{t:'b',o:'/',l:da[0],r:n};
if(c.div2)return{t:'b',o:'/',l:da[0],r:{t:'b',o:'*',l:{t:'n',v:'2'},r:n}};
if(c.div3)return{t:'b',o:'/',l:da[0],r:{t:'b',o:'*',l:{t:'n',v:'3'},r:{t:'b',o:'^',l:n,r:{t:'n',v:'2'}}}};
if(c.self)return{t:'b',o:'*',l:c.neg?{t:'b',o:'-',l:{t:'n',v:'1'},r:{t:'b',o:'^',l:n,r:{t:'n',v:'2'}}}:n,r:da[0]};
if(c.divlog)return{t:'b',o:'*',l:{t:'b',o:'/',l:{t:'n',v:'1'},r:{t:'b',o:'*',l:a[0],r:{t:'f',n:'ln',a:[{t:'n',v:'10'}]}}},r:da[0]};
if(c.sqrt1)return{t:'b',o:'/',l:c.neg?{t:'u',o:'-',a:{t:'n',v:'1'}}:{t:'n',v:'1'},r:{t:'b',o:'*',l:da[0],r:{t:'f',n:'sqrt',a:[{t:'b',o:'-',l:{t:'n',v:'1'},r:{t:'b',o:'^',l:a[0],r:{t:'n',v:'2'}}}]}}};
if(c.plus1)return{t:'b',o:'/',l:da[0],r:{t:'b',o:'+',l:{t:'n',v:'1'},r:{t:'b',o:'^',l:a[0],r:{t:'n',v:'2'}}}};
return null}}}
function simp(n){if(!n)return n;if(n.t==='n'||n.t==='v')return n;if(n.t==='u')return{t:'u',o:n.o,a:simp(n.a)};if(n.t==='f')return{t:'f',n:n.n,a:n.a.map(simp)};
if(n.t==='b'){let l=simp(n.l),r=simp(n.r);if(l.t==='n'&&r.t==='n'&&l.v!=='pi'&&l.v!=='e'&&r.v!=='pi'&&r.v!=='e'){try{const res=evN2({t:'b',o:n.o,l,r});if(Number.isFinite(res)&&Number.isInteger(res))return{t:'n',v:String(Math.round(res))}}catch{}}
if(n.o==='+'&&l.t==='n'&&l.v==='0')return r;if(n.o==='+'&&r.t==='n'&&r.v==='0')return l;if(n.o==='-'&&r.t==='n'&&r.v==='0')return l;if(n.o==='-'&&l.t==='n'&&l.v==='0')return{t:'u',o:'-',a:r};if(n.o==='*'&&((l.t==='n'&&l.v==='0')||(r.t==='n'&&r.v==='0')))return{t:'n',v:'0'};if(n.o==='*'&&l.t==='n'&&l.v==='1')return r;if(n.o==='*'&&r.t==='n'&&r.v==='1')return l;if(n.o==='/'&&r.t==='n'&&r.v==='1')return l;if(n.o==='/'&&l.t==='n'&&l.v==='0')return{t:'n',v:'0'};if(n.o==='^'&&r.t==='n'&&r.v==='0')return{t:'n',v:'1'};if(n.o==='^'&&r.t==='n'&&r.v==='1')return l;return{t:'b',o:n.o,l,r}}}

/* Trig exact */
function trigE(inp){inp=inp.trim().toLowerCase().replace(/\s+/g,'');const m=inp.match(/^(sin|cos|tan)\(([^)]+)\)$/);if(!m)return null;const fn=m[1],arg=m[2];const dm=arg.match(/^(\d+\.?\d*)(?:deg|°)?$/);if(dm){const ad=parseFloat(dm[1]),angs=[0,30,45,60,90,120,135,150,180,210,225,240,270,300,315,330,360];for(const a of angs)if(Math.abs(ad-a)<.01)return trigV(fn,...rf(a,180));return null}const pm=arg.match(/^(\d+\.?\d*)$/);if(pm){const val=parseFloat(pm[1]),pr=val/Math.PI;for(const[n,d]of[[0,1],[1,6],[1,4],[1,3],[1,2],[2,3],[3,4],[5,6],[1,1],[7,6],[5,4],[4,3],[3,2],[5,3],[7,4],[11,6],[2,1]])if(Math.abs(pr-n/d)<1e-9)return trigV(fn,n,d);return null}return null}
function rf(n,d){const g=gcd(Math.abs(n),Math.abs(d));return[n/g,d/g]}
function trigV(fn,n,d){const sv={'0/1':0,'1/6':'1/2','1/4':'s2/2','1/3':'s3/2','1/2':1,'2/3':'s3/2','3/4':'s2/2','5/6':'1/2','1/1':0,'7/6':'-1/2','5/4':'-s2/2','4/3':'-s3/2','3/2':-1,'5/3':'-s3/2','7/4':'-s2/2','11/6':'-1/2','2/1':0};const cv={'0/1':1,'1/6':'s3/2','1/4':'s2/2','1/3':'1/2','1/2':0,'2/3':'-1/2','3/4':'-s2/2','5/6':'-s3/2','1/1':-1,'7/6':'-s3/2','5/4':'-s2/2','4/3':'-1/2','3/2':0,'5/3':'1/2','7/4':'s2/2','11/6':'s3/2','2/1':1};const k=`${n}/${d}`,s=sv[k],c=cv[k];if(s===undefined)return null;const al=d===1?`${n}\\pi`:n===1?`\\frac{\\pi}{${d}}`:`\\frac{${n}\\pi}{${d}}`;function tl(v){if(typeof v==='number')return`${v}`;return v.replace('s2','\\sqrt{2}').replace('s3','\\sqrt{3}')}function tt(v){if(typeof v==='number')return`${v}`;return v.replace('s2','√2').replace('s3','√3')}let res;if(fn==='sin')res=s;else if(fn==='cos')res=c;else{if(typeof c==='number'&&c===0)return{ex:true,l:`\\tan(${al})=\\text{undefined}`,d:`tan(${n}π/${d}) = undefined`,st:[`Angle: ${T(al)}`,"Undefined (cos=0)"]};res=typeof s==='number'&&typeof c==='number'?c!==0?s/c:null:`${tt(s)}/${tt(c)}`}
const rl=tl(res),rt=tt(res);return{ex:true,l:`\\${fn}(${al})=${rl}`,d:`${fn}(${n}π/${d}) = ${rt}`,st:[`Angle: ${T(al)} = ${T((n/d*180).toFixed(0)+'^\\circ')}`,`Exact: ${T(`\\${fn}(${al})=${rl}`)}`]}}

/* Stats */
function stats(nums){const n=nums.length;if(!n)return null;const sum=nums.reduce((a,b)=>a+b,0),mean=sum/n,sorted=[...nums].sort((a,b)=>a-b),median=n%2?sorted[n/2|0]:(sorted[n/2-1]+sorted[n/2])/2;const freq={};let mf=0;nums.forEach(x=>{freq[x]=(freq[x]||0)+1;mf=Math.max(mf,freq[x])});const modes=Object.entries(freq).filter(([,f])=>f===mf).map(([v])=>v);const vr=nums.reduce((s,x)=>s+(x-mean)**2,0)/(n-1||1);const ff=v=>{const r=ric(v);for(let d=1;d<=1000;d++){const nm=Math.round(r*d);if(Math.abs(r-nm/d)<1e-9){const g=gcd(Math.abs(nm),d);return`${nm/g}/${d/g}`}}return r.toPrecision(8)};return{n,sum:ff(sum),mean:ff(mean),median:ff(median),modes:modes.map(ff),variance:ff(vr),stdDev:ff(Math.sqrt(vr)),min:ff(sorted[0]),max:ff(sorted[n-1]),range:ff(sorted[n-1]-sorted[0]),sorted}}

/* Answer comparison */
function parseAns(ans,sols){if(!ans||!ans.trim())return null;const vals=[];const parts=ans.split(/[,\s;]+/).filter(p=>p);for(const p of parts){const fm=p.match(/^(-?\d+)\s*\/\s*(-?\d+)$/);if(fm&&fm[2]!=='0'){vals.push({n:+fm[1],d:+fm[2],num:+fm[1]/+fm[2]});continue}const nm=parseFloat(p);if(!isNaN(nm))vals.push({n:Math.round(nm*1e9),d:1e9,num:nm})}return vals.length?vals:null}
function compareAns(userVals,correctSols){if(!userVals||!correctSols.length)return null;const results=[];const used=new Set();for(const uv of userVals){let matched=false;for(let i=0;i<correctSols.length;i++){if(used.has(i))continue;const cs=correctSols[i];const cn=cs.num!==undefined?cs.num:parseFloat((cs.d||'').match(/-?[\d.]+/)?.[0]||0);if(Math.abs(uv.num-cn)<0.01){results.push({user:uv,correct:cs,match:true});used.add(i);matched=true;break}}if(!matched)results.push({user:uv,correct:null,match:false})}
for(let i=0;i<correctSols.length;i++){if(!used.has(i))results.push({user:null,correct:correctSols[i],match:false})}
return results}

/* ===== MAIN SOLVE ===== */
function solve(input){
input=input.trim();if(!input)return{error:'Enter a problem'};
const trigR=trigE(input);if(trigR)return{cat:'trig',ex:true,rl:trigR.l,rd:trigR.d,st:trigR.st,sols:[{d:trigR.d,num:0,trig:true}]};
const nm=input.match(/^[\d\s.,\-]+$/);if(nm){const nums=input.split(/[,\s]+/).map(s=>parseFloat(s.trim())).filter(n=>!isNaN(n));if(nums.length>=2){const st=stats(nums);if(st)return{cat:'stats',ex:false,stats:st,rd:`Mean=${st.mean}, Median=${st.median}`,st:[`Data: {${st.sorted.join(', ')}}`,`n=${st.n}`,`Sum=${st.sum}`,`Mean=${st.mean}`,`Sorted: {${st.sorted.join(', ')}}`,`Median=${st.median}`,`Mode={${st.modes.join(', ')}}`,`Variance=${st.variance}`,`StdDev=${st.stdDev}`,`Range=${st.range}`],sols:[]}}}
let lhs,rhs,isEq=false;try{const ep=input.split('=');if(ep.length===2){isEq=true;lhs=parse(ep[0].trim());rhs=parse(ep[1].trim())}else{lhs=parse(input);rhs={t:'n',v:'0'}}}catch(e){return{error:`Parse: ${e.message}`}}
const vs=cv(lhs);cv(rhs,vs);vs.delete('e');vs.delete('pi');const vl=[...vs];
if(!vl.length){try{const ex=exE(lhs),rx=exE(rhs);if(ex&&rx){const r=ex.sub(rx);return{cat:'arith',ex:true,rl:r.toL(),rd:r.toS(),st:[`Expression: ${T(a2l(lhs))}`,`Exact: ${T(r.toL())}`,`Decimal: ${r.toN().toPrecision(12)}`],sols:[{d:r.toS(),num:r.toN()}]}}const val=evN2(lhs)-evN2(rhs),r=ric(val);return{cat:'arith',ex:Number.isInteger(r),rl:`${r}`,rd:`${r}`,st:[`Expression: ${T(a2l(lhs))}`,`Result: ${r}`],sols:[{d:`${r}`,num:r}]}}catch(e){return{error:`Eval: ${e}`}}}
const vn=vl[0];
const facM=input.match(/^factor\s*\((.+)\)$/i);if(facM){try{const inner=parse(facM[1].trim());const vs2=cv(inner);vs2.delete('e');vs2.delete('pi');if(vs2.size===1){const v2=[...vs2][0],poly=exP(inner,v2);if(poly){const fc=facP(poly,v2);return{cat:'factor',ex:true,rl:fc.f,rd:fc.f.replace(/\\frac\{([^}]*)\}\{([^}]*)\}/g,'$1/$2').replace(/\\sqrt\{([^}]*)\}/g,'√$1'),st:[`Original: ${T(a2l(inner))}`,`Polynomial: ${T(p2l(poly,v2))}`,`Factored: ${T(fc.f)}`],sols:[]}}}}catch{}}
const derM=input.match(/^(?:derive|differentiate|d\/dx)\s*(?:of\s*)?\((.+)\)$/i)||input.match(/^(?:derive|differentiate)\s+(.+)$/i);if(derM){try{const inner=parse(derM[1].trim());const vs2=cv(inner);vs2.delete('e');vs2.delete('pi');const v2=vs2.size?[...vs2][0]:'x';const d=simp(dv(inner,v2)),dl=a2l(d);return{cat:'calc',ex:true,rl:`\\frac{d}{d${v2}}(${a2l(inner)})=${dl}`,rd:`d/d${v2} = ${dl}`,st:[`f(${v2}) = ${T(a2l(inner))}`,`f'(${v2}) = ${T(dl)}`],sols:[]}}catch(e){return{error:`Diff: ${e}`}}}
const lp=exP(lhs,vn),rp=exP(rhs,vn);
if(lp&&rp){const poly={};const ak=new Set([...Object.keys(lp),...Object.keys(rp)]);for(const k of ak){const l=lp[k]||F(0),r=rp[k]||F(0),df=l.sub(r);if(!df.z())poly[k]=df}
const deg=pd(poly),pl=p2l(poly,vn),st=[`Standard form: ${T(`${pl}=0`)}`];
if(deg<=2){const a=poly[2]||F(0),b=poly[1]||F(0),c=poly[0]||F(0);let res=deg===1?sLin(b,c):sQuad(a,b,c);if(res.st)st.push(...res.st);const sols=res.sol?res.sol.map(s=>({...s,num:s.val?s.val.toN():parseFloat((s.d||'').replace(/[^-\d.]/g,''))})):(res.val?[{d:res.d,l:res.l,num:res.val.toN()}]:[]);return{cat:'algebra',ex:res.ex,pl,poly,vn,sols,rl:res.l||res.sol?.map(s=>s.l).join(', ')||res.tx,rd:res.d||res.sol?.map(s=>s.d).join(', ')||res.tx,st,rtp:res.tp,irr:res.irr}}
if(deg>2&&deg<=4){const lc=poly[deg]||F(0),cc=poly[0]||F(0);if(lc.i()&&cc.i()){const pfs=gf(Math.abs(cc.n)),qfs=gf(Math.abs(lc.n)),cands=new Set();for(const p of pfs)for(const q of qfs){cands.add(F(p,q));cands.add(F(-p,q))}const found=[];let rem={...poly};for(const r of cands){if(found.length>=deg)break;let val=F(0);for(const k in rem){let t=rem[k];for(let i=0;i<+k;i++)t=t.mul(r);val=val.add(t)}if(val.z()){found.push(r);const np={};const dg=pd(rem);let carry=F(0);for(let i=dg;i>=1;i--){const c=rem[i]||F(0);np[i-1]=carry.add(c);carry=np[i-1].mul(r)}rem=np}}
if(found.length){for(const r of found)st.push(`Root: ${T(`${vn}=${r.toL()}`)}`);const rd=pd(rem);if(rd===2){const qr=sQuad(rem[2]||F(0),rem[1]||F(0),rem[0]||F(0));if(qr.st)st.push(...qr.st);if(qr.sol)for(const s of qr.sol)found.push(s)}const sols=found.map(r=>r instanceof Fr?{d:`${vn}=${r.toS()}`,l:`${vn}=${r.toL()}`,num:r.toN()}:{...r,num:parseFloat((r.d||'').replace(/[^-\d.]/g,''))});return{cat:'algebra',ex:true,pl,sols,rl:sols.map(s=>s.l).join(', '),rd:sols.map(s=>s.d).join(', '),st}}}
const diff={t:'b',o:'-',l:lhs,r:rhs},nr=numS(diff,vn);if(nr)return{cat:'algebra',ex:false,pl,sols:nr.map(r=>({d:`${vn}≈${r.toPrecision(8)}`,l:`${vn}\\approx${r.toPrecision(8)}`,num:r})),rl:nr.map(r=>`${vn}\\approx${r.toPrecision(8)}`).join(', '),rd:nr.map(r=>`${vn} ≈ ${r.toPrecision(8)}`).join(', '),st:[`Degree ${deg}: numerical`,...nr.map(r=>`Found: ${vn}≈${r.toPrecision(10)}`)]};return{error:`Cannot solve degree-${deg}`}}
const diff={t:'b',o:'-',l:lhs,r:rhs},nr=numS(diff,vn);if(nr)return{cat:'algebra',ex:false,sols:nr.map(r=>({d:`${vn}≈${r.toPrecision(8)}`,l:`${vn}\\approx${r.toPrecision(8)}`,num:r})),rl:nr.map(r=>`${vn}\\approx${r.toPrecision(8)}`).join(', '),rd:nr.map(r=>`${vn} ≈ ${r.toPrecision(8)}`).join(', '),st:[`Numerical`,...nr.map(r=>`Found: ${vn}≈${r.toPrecision(10)}`)]};return{error:'No solutions found'}}
if(isEq){const diff={t:'b',o:'-',l:lhs,r:rhs},nr=numS(diff,vn);if(nr)return{cat:'algebra',ex:false,sols:nr.map(r=>({d:`${vn}≈${r.toPrecision(8)}`,l:`${vn}\\approx${r.toPrecision(8)}`,num:r})),rl:nr.map(r=>`${vn}\\approx${r.toPrecision(8)}`).join(', '),rd:nr.map(r=>`${vn} ≈ ${r.toPrecision(8)}`).join(', '),st:[`Numerical`,...nr.map(r=>`Found: ${vn}≈${r.toPrecision(10)}`)]};return{error:'Cannot solve'}}
const d=simp(dv(lhs,vn)),dl=a2l(d);return{cat:'calc',ex:true,rl:`\\frac{d}{d${vn}}(${a2l(lhs)})=${dl}`,rd:`d/d${vn} = ${dl}`,st:[`Expression: ${T(a2l(lhs))}`,`Auto-derivative: ${T(`\\frac{d}{d${vn}}=${dl}`)}`,`Tip: add "=0" to solve`],sols:[]}
}

/* ===== UI ===== */
const pI=document.getElementById('pI'),aI=document.getElementById('aI'),sB=document.getElementById('sB');
const cS=document.getElementById('cS'),sS=document.getElementById('sS'),tS=document.getElementById('tS'),tB=document.getElementById('tB');
const eB=document.getElementById('eB'),toast=document.getElementById('toast');
let curCat='all';

const EXS={all:['2/3 + 5/7','3x^2-12x+9=0','sin(pi/6)','derive(x^3-3x^2+2x)','factor(x^2-9)','4,8,6,5,3,2,8,9'],arith:['2/3+5/7','3/4-1/6','7/8*4/5','2^10'],algebra:['2x+5=13','3x^2-12x+9=0','x^2-5x+6=0','x^2+4=0','x^3-6x^2+11x-6=0'],calc:['derive(x^3-3x^2+2x)','derive(sin(x)*x^2)','derive(ln(x^2+1))'],trig:['sin(pi/6)','cos(pi/4)','tan(pi/3)','sin(5pi/6)'],factor:['factor(x^2-9)','factor(x^2-5x+6)','factor(x^3-1)','factor(2x^2+5x-3)'],stats:['4,8,6,5,3,2,8,9,2,5','10,20,30,40,50','1,2,2,3,3,3,4,4,5']};

function renderEx(){(EXS[curCat]||EXS.all).forEach(e=>{const b=document.createElement('button');b.className='chip';b.textContent=e;b.onclick=()=>{pI.value=e;aI.value='';go()};eB.appendChild(b)})}
document.getElementById('cB').addEventListener('click',e=>{if(!e.target.classList.contains('cat'))return;document.querySelectorAll('.cat').forEach(b=>b.classList.remove('on'));e.target.classList.add('on');curCat=e.target.dataset.c;eB.innerHTML='';renderEx()});
function showToast(m){toast.textContent=m;toast.classList.add('show');setTimeout(()=>toast.classList.remove('show'),3000)}

function render(res,userAns){
cS.classList.add('hidden');sS.classList.add('hidden');tS.classList.add('hidden');
if(res.error){sS.classList.remove('hidden');sS.innerHTML=`<div class="card"><div style="padding:20px 24px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:10px"><i class="fa-solid fa-circle-exclamation" style="color:var(--no)"></i><span style="color:var(--no);font-weight:600">Error</span></div><div style="padding:20px 24px;color:var(--no);font-size:14px">${res.error}</div></div>`;return}

// Comparison section
if(userAns&&res.sols&&res.sols.length&&!res.stats){
cS.classList.remove('hidden');
const uv=parseAns(userAns,res.sols),cmp=compareAns(uv,res.sols);
let h='<div class="card"><div style="padding:16px 20px;border-bottom:1px solid var(--border);font-weight:600;font-size:14px"><i class="fa-solid fa-code-compare mr-2" style="color:var(--accent)"></i>Answer Comparison</div><div style="padding:20px">';
if(!cmp||!uv){h+='<p style="color:var(--muted);font-size:13px">Could not parse your answer for comparison. See the correct solution below.</p>'}
else{const allMatch=cmp.every(c=>c.match);h+=`<div style="margin-bottom:16px">${allMatch?'<span class="badge b-ok"><i class="fa-solid fa-check" style="font-size:9px"></i> Correct</span>':'<span class="badge b-no"><i class="fa-solid fa-xmark" style="font-size:9px"></i> Incorrect</span>'}</div>`;
h+='<div class="cgrid" style="display:grid;grid-template-columns:1fr 1fr;gap:16px">';
h+='<div style="padding:14px;border-radius:10px;background:var(--bg2);border:1px solid var(--border)"><div style="font-size:10px;text-transform:uppercase;letter-spacing:1px;color:var(--muted);margin-bottom:8px">Your Answer</div>';uv.forEach(v=>{h+=`<div style="font-family:JetBrains Mono,monospace;font-size:14px;margin-bottom:4px">${v.d===1?v.n:`${v.n}/${v.d}`}</div>`});h+='</div>';
h+='<div style="padding:14px;border-radius:10px;background:var(--bg2);border:1px solid var(--border)"><div style="font-size:10px;text-transform:uppercase;letter-spacing:1px;color:var(--muted);margin-bottom:8px">Correct Answer</div>';res.sols.forEach(s=>{h+=`<div style="font-family:JetBrains Mono,monospace;font-size:14px;margin-bottom:4px">${T(s.l||s.d)}</div>`});h+='</div></div>';
// Details
h+='<div style="margin-top:16px">';cmp.forEach(c=>{if(c.match)h+=`<div style="padding:8px 12px;border-radius:6px;background:var(--ok-g);border:1px solid rgba(0,214,143,.15);margin-bottom:6px;font-size:13px;color:var(--ok)"><i class="fa-solid fa-check mr-2"></i>Matched: ${T(c.correct.l||c.correct.d)}</div>`;else if(c.user)h+=`<div style="padding:8px 12px;border-radius:6px;background:var(--no-g);border:1px solid rgba(255,92,106,.15);margin-bottom:6px;font-size:13px;color:var(--no)"><i class="fa-solid fa-xmark mr-2"></i>Your answer ${c.user.d===1?c.user.n:c.user.n+'/'+c.user.d} does not match any solution</div>`;else h+=`<div style="padding:8px 12px;border-radius:6px;background:var(--no-g);border:1px solid rgba(255,92,106,.15);margin-bottom:6px;font-size:13px;color:var(--no)"><i class="fa-solid fa-xmark mr-2"></i>Missing solution: ${T(c.correct.l||c.correct.d)}</div>`});h+='</div>'}h+='</div></div>';cS.innerHTML=h}

// Solution section
sS.classList.remove('hidden');let sh='<div class="card"><div style="padding:16px 20px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:10px"><i class="fa-solid fa-check-circle" style="color:var(--accent)"></i><span style="font-weight:600;font-size:14px">Solution</span><div style="margin-left:auto">'+(res.ex!==false?'<span class="badge b-ok"><i class="fa-solid fa-bullseye" style="font-size:9px"></i> Exact</span>':'<span class="badge b-no"><i class="fa-solid fa-approximate" style="font-size:9px"></i> Approx</span>')+'</div></div><div style="padding:20px">';
if(res.stats){const s=res.stats;sh+='<div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:10px">';[['Count',s.n],['Sum',s.sum],['Mean',s.mean],['Median',s.median],['Mode(s)',s.modes.join(', ')],['Variance',s.variance],['Std Dev',s.stdDev],['Min',s.min],['Max',s.max],['Range',s.range]].forEach(([l,v])=>{sh+=`<div style="padding:10px;border-radius:8px;background:var(--bg2);border:1px solid var(--border)"><div style="font-size:10px;text-transform:uppercase;letter-spacing:1px;color:var(--muted);margin-bottom:3px">${l}</div><div style="font-family:JetBrains Mono,monospace;font-size:14px">${v}</div></div>`});sh+='</div>'}
else if(res.sols&&res.sols.length)res.sols.forEach(s=>{sh+=`<div style="font-family:JetBrains Mono,monospace;font-size:15px;margin-bottom:6px">${T(s.l||s.d,true)}</div>`});
else sh+=`<div style="font-family:JetBrains Mono,monospace;font-size:15px">${T(res.rl,true)}</div>`;
sh+='</div></div>';sS.innerHTML=sh;

// Steps
if(res.st&&res.st.length){tS.classList.remove('hidden');tB.innerHTML=res.st.map((s,i)=>`<div class="step"><span class="sn">${i+1}</span>${s}</div>`).join('')}
}

function go(){const expr=pI.value.trim(),ans=aI.value.trim();if(!expr){showToast('Enter a problem');return}sB.disabled=true;sB.innerHTML='<span class="spinner"></span> Solving...';
setTimeout(()=>{try{const res=solve(expr);render(res,ans)}catch(e){render({error:`Error: ${e.message}`},'')}sB.disabled=false;sB.innerHTML='<i class="fa-solid fa-magnifying-glass-chart mr-2"></i>Analyze'},30)}

sB.onclick=go;pI.onkeydown=e=>{if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();go()}};
renderEx();pI.focus();

// Ambient particles
const cv2=document.createElement('canvas');cv2.style.cssText='position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.3';document.body.prepend(cv2);const cx=cv2.getContext('2d');let pts=[];
function rsz(){cv2.width=innerWidth;cv2.height=innerHeight}rsz();addEventListener('resize',rsz);
for(let i=0;i<35;i++)pts.push({x:Math.random()*cv2.width,y:Math.random()*cv2.height,vx:(Math.random()-.5)*.3,vy:(Math.random()-.5)*.3,r:Math.random()*1.5+.5,a:Math.random()*.4+.1});
const mq=matchMedia('(prefers-reduced-motion:reduce)');let anim=!mq.matches;mq.onchange=()=>anim=!mq.matches;
(function draw(){requestAnimationFrame(draw);if(!anim)return;cx.clearRect(0,0,cv2.width,cv2.height);for(const p of pts){p.x+=p.vx;p.y+=p.vy;if(p.x<0)p.x=cv2.width;if(p.x>cv2.width)p.x=0;if(p.y<0)p.y=cv2.height;if(p.y>cv2.height)p.y=0;cx.beginPath();cx.arc(p.x,p.y,p.r,0,Math.PI*2);cx.fillStyle=`rgba(0,201,167,${p.a})`;cx.fill()}for(let i=0;i<pts.length;i++)for(let j=i+1;j<pts.length;j++){const dx=pts[i].x-pts[j].x,dy=pts[i].y-pts[j].y,d=Math.sqrt(dx*dx+dy*dy);if(d<120){cx.beginPath();cx.moveTo(pts[i].x,pts[i].y);cx.lineTo(pts[j].x,pts[j].y);cx.strokeStyle=`rgba(0,201,167,${.05*(1-d/120)})`;cx.stroke()}}})();
</script>
</body>
</html>
