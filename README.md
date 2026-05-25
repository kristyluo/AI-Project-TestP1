# ChainSmith Landing Page

Vintage editorial landing page for **ChainSmith**, built from the [ChainSmith 信息架构](https://drive.google.com/file/d/1QZusAl-PnWZ1loCDHgcSL8wDE85I1GqC/view?usp=sharing) Google Drive brief. Visual style references the [Dribbble Kitchen Equipment Website](https://dribbble.com/shots/19022029-Kitchen-Equipment-Website) retro palette (cream, burgundy, forest, gold, serif typography).

## Preview locally

```bash
cd /Users/57block/AI_P/TestP1
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080)

Or with Node:

```bash
/Applications/Cursor.app/Contents/Resources/app/resources/helpers/node -e "
const http=require('http'),fs=require('fs'),p=require('path');
http.createServer((q,s)=>{let f=q.url==='/'?'/index.html':q.url;f=p.join(process.cwd(),f);
fs.readFile(f,(e,d)=>{if(e){s.writeHead(404);return s.end();}
const t={'.html':'text/html','.css':'text/css','.js':'application/javascript','.svg':'image/svg+xml'};
s.writeHead(200,{'Content-Type':t[p.extname(f)]||'text/plain'});s.end(d);});}).listen(8080,()=>console.log('http://localhost:8080'));
"
```

## Page sections (from IA doc)

1. Hero — release-level problem & CTAs  
2. The Problem — four risk bullets  
3. What ChainSmith Is  
4. Verification ≠ feature testing  
5. What teams use ChainSmith for (4 cards)  
6. Workflow — four steps  
7. OSS + Verification Services  
8. Who it's for  
9. Final CTA  

## Files

- `index.html` — structure & copy  
- `styles.css` — vintage design system  
- `script.js` — mobile nav  
- `assets/logo.svg` — ChainSmith mark  
