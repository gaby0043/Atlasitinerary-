# Atlasitinerary-
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Atlas — Itinerary Builder</title>

<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#F5F2ED;--white:#FFF;--ink:#16140D;--mid:#58544C;--soft:#9B968E;
  --border:#E0DBD3;--warm:#EDE8DF;--navy:#1A2840;--navy2:#2C3E5E;
  --gold:#B07838;--goldp:#FBF5EA;--goldb:#D4A254;
  --green:#3A6B4A;--greenp:#EAF3EE;
  --red:#B03020;--redp:#FDECEA;
  --blue:#2D5FA0;--bluep:#EBF0FA;
  --sh:0 2px 16px rgba(22,20,13,.07);--sh2:0 8px 32px rgba(22,20,13,.12)
}
html,body{min-height:100vh;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:var(--bg);color:var(--ink);font-size:14px;line-height:1.5;-webkit-font-smoothing:antialiased}
.topbar{background:var(--navy);height:54px;display:flex;align-items:center;justify-content:space-between;padding:0 20px;position:sticky;top:0;z-index:300;gap:12px}
.tlogo{font-family:'Georgia','Times New Roman',serif;font-size:22px;font-weight:600;color:#fff;letter-spacing:.06em;flex-shrink:0}
.tlogo em{font-style:italic;color:var(--goldb)}
.tsteps{display:flex;gap:2px;flex:1;justify-content:center}
.ts{padding:5px 11px;border-radius:100px;font-size:11px;font-weight:500;color:rgba(255,255,255,.4);cursor:pointer;transition:all .2s;letter-spacing:.04em;text-transform:uppercase;white-space:nowrap}
.ts.active{background:var(--gold);color:#fff}
.ts.done{color:rgba(255,255,255,.65)}
.ts.done::before{content:'✓ '}
.toast-wrap{position:fixed;top:62px;right:16px;z-index:500;display:flex;flex-direction:column;gap:6px;pointer-events:none}
.toast{background:var(--ink);color:#fff;padding:8px 14px;border-radius:8px;font-size:12px;font-weight:500;opacity:0;transform:translateX(16px);transition:all .28s;pointer-events:none;max-width:260px}
.toast.show{opacity:1;transform:translateX(0)}
.toast.success{background:var(--green)}.toast.warn{background:var(--gold)}.toast.error{background:var(--red)}
.asdot{width:7px;height:7px;border-radius:50%;background:rgba(255,255,255,.2);flex-shrink:0;transition:background .3s}
.asdot.saved{background:#4ade80}
.stage{display:none;min-height:calc(100vh - 54px);animation:fu .28s ease both}
.stage.active{display:block}
@keyframes fu{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:translateY(0)}}
.shell{max-width:900px;margin:0 auto;padding:28px 20px 80px}
.shell.wide{max-width:1160px}
.welcome{min-height:calc(100vh - 54px);background:linear-gradient(135deg,var(--navy) 0%,var(--navy2) 100%);display:flex;align-items:center;justify-content:center;padding:48px 24px}
.wcard{text-align:center;max-width:540px}
.wbadge{display:inline-block;background:rgba(212,162,84,.15);border:1px solid rgba(212,162,84,.3);color:var(--goldb);font-size:10px;font-weight:600;letter-spacing:.18em;text-transform:uppercase;padding:6px 16px;border-radius:100px;margin-bottom:20px}
.wtitle{font-family:'Georgia','Times New Roman',serif;font-size:clamp(34px,6vw,58px);font-weight:300;color:#fff;line-height:1.05;margin-bottom:14px}
.wtitle em{font-style:italic;color:var(--goldb)}
.wsub{font-size:15px;font-weight:300;color:rgba(255,255,255,.5);max-width:400px;margin:0 auto 26px;line-height:1.7}
.wfeats{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-bottom:30px}
.wf{display:flex;align-items:center;gap:5px;font-size:12px;color:rgba(255,255,255,.45)}
.wfd{width:4px;height:4px;border-radius:50%;background:var(--goldb);flex-shrink:0}
.sh{margin-bottom:22px}
.stag{font-size:10px;font-weight:600;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin-bottom:6px}
.stitle{font-family:'Georgia','Times New Roman',serif;font-size:clamp(22px,4vw,32px);font-weight:400;color:var(--ink);line-height:1.1}
.stitle em{font-style:italic}
.ssub{font-size:13px;color:var(--soft);font-weight:300;margin-top:4px}
.card{background:var(--white);border:1px solid var(--border);border-radius:12px;padding:20px;margin-bottom:12px;box-shadow:var(--sh)}
.ct{font-family:'Georgia','Times New Roman',serif;font-size:16px;font-weight:600;color:var(--ink);margin-bottom:14px;display:flex;align-items:center;gap:6px}
.fg{display:flex;flex-direction:column;gap:4px}
.fg.full{grid-column:1/-1}
.fl{font-size:10px;font-weight:600;letter-spacing:.09em;text-transform:uppercase;color:var(--soft)}
.fi,.fs,.ft{width:100%;padding:9px 11px;border:1.5px solid var(--border);border-radius:8px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:13px;color:var(--ink);background:var(--white);outline:none;transition:border-color .18s,box-shadow .18s}
.fi:focus,.fs:focus,.ft:focus{border-color:var(--gold);box-shadow:0 0 0 3px var(--goldp)}
.fi::placeholder,.ft::placeholder{color:#C2BBB0}
.fi.err,.fs.err{border-color:var(--red)!important}
.ft{resize:vertical;min-height:58px}
.fs{cursor:pointer;appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='7'%3E%3Cpath d='M1 1l4 4 4-4' stroke='%239B968E' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 10px center;padding-right:28px}
.gr{display:grid;gap:11px}
.g2{grid-template-columns:1fr 1fr}.g3{grid-template-columns:1fr 1fr 1fr}.g4{grid-template-columns:1fr 1fr 1fr 1fr}
.btn{border:none;border-radius:8px;padding:9px 18px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:13px;font-weight:600;cursor:pointer;transition:all .18s;display:inline-flex;align-items:center;gap:6px;white-space:nowrap}
.btn-p{background:var(--navy);color:#fff}.btn-p:hover{background:var(--navy2)}
.btn-g{background:var(--gold);color:#fff}.btn-g:hover{background:var(--goldb)}
.btn-ghost{background:none;border:1.5px solid var(--border);color:var(--mid)}.btn-ghost:hover{border-color:var(--mid);color:var(--ink)}
.btn-sm{padding:5px 12px;font-size:12px}
.btn-ico{background:none;border:none;cursor:pointer;color:var(--soft);font-size:14px;padding:2px 4px;line-height:1;transition:color .15s}
.btn-ico:hover{color:var(--ink)}.btn-ico.del:hover{color:var(--red)}
.btn-dash{background:none;border:1.5px dashed var(--border);border-radius:8px;padding:8px 14px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:12px;font-weight:500;color:var(--mid);cursor:pointer;transition:all .18s;display:inline-flex;align-items:center;gap:5px}
.btn-dash:hover{border-color:var(--gold);color:var(--gold)}
.snav{display:flex;justify-content:space-between;align-items:center;margin-top:20px;padding-top:14px;border-top:1px solid var(--border)}
.verr{background:var(--redp);border:1px solid rgba(176,48,32,.25);border-radius:8px;padding:10px 14px;margin-bottom:12px;font-size:12px;color:var(--red);display:none}
.verr.show{display:block}
/* TZ */
.tz-wrap{position:relative}
.tz-inp{width:100%;padding:9px 11px;border:1.5px solid var(--border);border-radius:8px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:13px;color:var(--ink);background:var(--white);outline:none;transition:border-color .18s}
.tz-inp:focus{border-color:var(--gold);box-shadow:0 0 0 3px var(--goldp)}
.tz-dd{position:absolute;left:0;right:0;top:calc(100% + 3px);background:var(--white);border:1.5px solid var(--border);border-radius:9px;box-shadow:var(--sh2);z-index:200;max-height:180px;overflow-y:auto;display:none}
.tz-dd.open{display:block}
.tz-opt{padding:7px 11px;font-size:12px;cursor:pointer;border-bottom:1px solid var(--border);transition:background .1s}
.tz-opt:last-child{border-bottom:none}
.tz-opt:hover,.tz-opt.hi{background:var(--goldp)}
/* FLIGHT */
.fcard{background:var(--white);border:1px solid var(--border);border-radius:11px;padding:16px;margin-bottom:10px}
.fhdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;flex-wrap:wrap;gap:6px}
.flbl{font-size:11px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);display:flex;align-items:center;gap:6px}
.fdur-badge{font-size:11px;font-weight:500;background:var(--bluep);color:var(--blue);padding:2px 9px;border-radius:100px}
/* WEEK */
.wgrid{display:grid;border:1px solid var(--border);border-radius:11px;overflow:hidden;background:var(--white);box-shadow:var(--sh);margin-bottom:10px}
.whdr{display:grid;background:var(--navy)}
.whc{padding:8px 6px;text-align:center;font-size:10px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:rgba(255,255,255,.55);border-right:1px solid rgba(255,255,255,.07)}
.whc:last-child{border-right:none}
.wrow{display:grid;border-top:1px solid var(--border)}
.wc{min-height:80px;padding:6px;border-right:1px solid var(--border);cursor:pointer;transition:background .13s}
.wc:last-child{border-right:none}
.wc:hover{background:var(--goldp)}
.wc.focused{background:var(--goldp);box-shadow:inset 0 0 0 2px var(--gold)}
.wcd{font-size:10px;font-weight:600;color:var(--soft);margin-bottom:3px;display:flex;justify-content:space-between}
.wcc{font-size:9px;color:var(--green);font-weight:600}
.wev{font-size:10px;font-weight:500;padding:2px 5px;border-radius:4px;margin-bottom:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ev-flight{background:#DBEAFE;color:#1D4ED8}.ev-hotel{background:var(--bluep);color:var(--blue)}
.ev-activity{background:var(--goldp);color:var(--gold)}.ev-transport{background:var(--greenp);color:var(--green)}
.ev-misc{background:var(--warm);color:var(--mid)}.ev-meal{background:#FDF4E3;color:#92400E}
.ev-conflict{background:var(--redp);color:var(--red)}.ev-more{font-size:9px;color:var(--soft);padding-left:3px}
/* COST SIDEBAR */
.s4-layout{display:flex;gap:14px;align-items:flex-start}
.s4-main{flex:1;min-width:0}
.cost-sidebar{width:210px;flex-shrink:0;position:sticky;top:66px}
.csb{background:var(--white);border:1px solid var(--border);border-radius:11px;padding:14px;box-shadow:var(--sh);margin-bottom:10px}
.csb-title{font-size:10px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);margin-bottom:9px}
.csb-row{display:flex;justify-content:space-between;font-size:11px;padding:3px 0;border-bottom:1px solid var(--border)}
.csb-row:last-of-type{border-bottom:none}
.csb-total{display:flex;justify-content:space-between;font-size:13px;font-weight:600;margin-top:8px;padding-top:8px;border-top:2px solid var(--gold)}
/* FOCUS */
.dfocus{display:none}
.dfocus.open{display:block;animation:fu .2s ease both}
.dfhdr{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:12px;flex-wrap:wrap;gap:8px}
.dftitle{font-family:'Georgia','Times New Roman',serif;font-size:21px;font-weight:400;color:var(--ink)}
.dftitle em{font-style:italic;color:var(--gold)}
/* ITEM CARDS — stable DOM, no rebuild on type */
.icard{background:var(--white);border:1.5px solid var(--border);border-radius:11px;padding:14px;margin-bottom:8px}
.icard.conflict{border-color:var(--red)!important}
.icard-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:11px}
.ibadge{font-size:10px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;padding:2px 9px;border-radius:100px}
.ib-hotel{background:var(--bluep);color:var(--blue)}
.ib-activity{background:var(--goldp);color:var(--gold)}
.ib-transport{background:var(--greenp);color:var(--green)}
.ib-misc{background:var(--warm);color:var(--mid)}
.ib-meal{background:#FDF4E3;color:#92400E}
.ic-acts{display:flex;gap:3px;align-items:center}
.cbadge{font-size:10px;font-weight:600;padding:2px 8px;border-radius:100px;background:var(--redp);color:var(--red);border:1px solid rgba(176,48,32,.25)}
/* IMAGE DROP ZONE */
.img-zone{position:relative;border:2px dashed var(--border);border-radius:10px;background:var(--warm);transition:border-color .18s,background .18s;overflow:hidden;cursor:pointer}
.img-zone:hover,.img-zone.drag-over{border-color:var(--gold);background:var(--goldp)}
.img-zone.has-img{border-style:solid;border-color:var(--border);background:transparent;padding:0}
.img-zone-empty{display:flex;flex-direction:column;align-items:center;justify-content:center;padding:18px 12px;gap:6px;pointer-events:none}
.img-zone-empty .iz-icon{font-size:24px;opacity:.5}
.img-zone-empty .iz-label{font-size:11px;font-weight:500;color:var(--mid);text-align:center;line-height:1.4}
.img-zone-empty .iz-sub{font-size:10px;color:var(--soft);text-align:center}
.img-zone-preview{width:100%;height:110px;object-fit:cover;display:block;border-radius:8px}
.img-zone-overlay{position:absolute;inset:0;background:rgba(22,20,13,.5);display:flex;align-items:center;justify-content:center;gap:8px;opacity:0;transition:opacity .18s;border-radius:8px}
.img-zone:hover .img-zone-overlay{opacity:1}
.iz-ovr-btn{background:rgba(255,255,255,.9);border:none;border-radius:6px;padding:6px 12px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:11px;font-weight:600;color:var(--ink);cursor:pointer;transition:background .15s}
.iz-ovr-btn:hover{background:#fff}
.img-zone input[type=file]{display:none}
.img-url-row{display:flex;gap:6px;margin-top:5px}
.img-url-inp{flex:1;padding:7px 10px;border:1.5px solid var(--border);border-radius:7px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:12px;color:var(--ink);background:var(--white);outline:none}
.img-url-inp:focus{border-color:var(--gold);box-shadow:0 0 0 2px var(--goldp)}
.img-url-inp::placeholder{color:#C2BBB0}
.img-url-btn{padding:7px 12px;border:1.5px solid var(--border);border-radius:7px;background:var(--white);font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:11px;font-weight:600;color:var(--mid);cursor:pointer;transition:all .15s;white-space:nowrap}
.img-url-btn:hover{border-color:var(--gold);color:var(--gold)}
/* Hidden canvas for palette extraction */
#paletteCanvas{display:none;position:absolute;top:-9999px}
.cat-wrap{display:flex;gap:4px;flex-wrap:wrap;margin-top:5px}
.cat{font-size:10px;padding:2px 8px;border-radius:100px;border:1px solid var(--border);cursor:pointer;transition:all .13s;color:var(--mid);background:var(--white);user-select:none}
.cat.sel{background:var(--navy);border-color:var(--navy);color:#fff}
/* UNSCHEDULED */
.unsched{background:var(--warm);border:1.5px dashed var(--border);border-radius:9px;padding:12px;margin-bottom:10px}
/* TIMEZONE BANNER */
.tz-banner{display:flex;align-items:center;gap:8px;padding:8px 14px;background:var(--bluep);border:1px solid rgba(45,95,160,.2);border-radius:9px;margin-bottom:12px;font-size:12px;color:var(--blue);font-weight:500}
.tz-banner span{font-weight:400;color:var(--mid)}
/* TIMELINE */
.tl{position:relative;padding-left:46px}
.tl::before{content:'';position:absolute;left:20px;top:0;bottom:0;width:2px;background:var(--border);border-radius:1px}
.tli{position:relative;margin-bottom:8px;transition:opacity .15s}
.tli.dragging{opacity:.45;pointer-events:none}
.tli.drag-over-top::before{content:'';display:block;height:3px;background:var(--gold);border-radius:2px;margin-bottom:4px}
.tli.drag-over-bottom::after{content:'';display:block;height:3px;background:var(--gold);border-radius:2px;margin-top:4px}
.tld{position:absolute;left:-30px;top:13px;width:11px;height:11px;border-radius:50%;border:2px solid var(--white)}
.tld.flight{background:var(--blue);box-shadow:0 0 0 2px var(--blue)}
.tld.hotel{background:var(--navy);box-shadow:0 0 0 2px var(--navy)}
.tld.activity{background:var(--gold);box-shadow:0 0 0 2px var(--gold)}
.tld.transport{background:var(--green);box-shadow:0 0 0 2px var(--green)}
.tld.misc{background:var(--soft);box-shadow:0 0 0 2px var(--soft)}
.tld.meal{background:#92400E;box-shadow:0 0 0 2px #92400E}
.tlc{background:var(--white);border:1px solid var(--border);border-radius:8px;padding:9px 12px;box-shadow:0 1px 4px rgba(22,20,13,.05);transition:box-shadow .15s,border-color .15s}
.tlc.conflict{border-color:var(--red);background:var(--redp)}
.tlc.locked{border-color:rgba(176,48,32,.35);background:#FFF8F6}
.tltop{display:flex;align-items:flex-start;justify-content:space-between;gap:6px}
.tlname{font-size:13px;font-weight:600;color:var(--ink);flex:1;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tltime{font-size:11px;font-weight:500;background:var(--bluep);color:var(--blue);padding:2px 7px;border-radius:100px;white-space:nowrap;flex-shrink:0}
.tldur{font-size:10px;color:var(--gold);margin-top:1px}
.tldesc{font-size:11px;color:var(--soft);margin-top:2px}
.tlprice{font-size:11px;font-weight:600;color:var(--green);margin-top:2px}
.tlgap{display:flex;align-items:center;gap:6px;padding:3px 0;color:var(--soft);font-size:10px}
.tlgap-l{flex:1;height:1px;background:repeating-linear-gradient(90deg,var(--border) 0,var(--border) 4px,transparent 4px,transparent 8px)}
/* DRAG HANDLE + LOCK */
.tl-row-actions{display:flex;align-items:center;gap:4px;flex-shrink:0}
.drag-handle{cursor:grab;color:var(--soft);font-size:14px;padding:1px 3px;line-height:1;user-select:none;touch-action:none}
.drag-handle:hover{color:var(--mid)}
.drag-handle:active{cursor:grabbing}
.lock-btn{background:none;border:none;cursor:pointer;font-size:13px;padding:1px 3px;line-height:1;opacity:.5;transition:opacity .15s}
.lock-btn:hover{opacity:1}
.lock-btn.locked{opacity:1;color:var(--red)}
/* RETIME TOOLTIP */
.retime-ghost{position:fixed;background:var(--navy);color:#fff;font-size:12px;font-weight:600;padding:4px 10px;border-radius:6px;pointer-events:none;z-index:999;white-space:nowrap;box-shadow:var(--sh2);display:none}
/* LOCK BADGE ON ITEM FORM */
.lock-badge{font-size:10px;font-weight:600;padding:2px 8px;border-radius:100px;background:rgba(176,48,32,.1);color:var(--red);border:1px solid rgba(176,48,32,.2);display:inline-flex;align-items:center;gap:4px}
/* QUOTE */
.qsec{background:var(--white);border:1px solid var(--border);border-radius:11px;margin-bottom:12px;overflow:hidden;box-shadow:var(--sh)}
.qhd{background:var(--navy);color:#fff;padding:9px 15px;font-size:11px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;display:flex;justify-content:space-between}
.qrow{display:flex;justify-content:space-between;align-items:center;padding:8px 15px;border-bottom:1px solid var(--border);font-size:13px}
.qrow:last-child{border-bottom:none}
.qk{color:var(--mid)}.qv{font-weight:600;color:var(--ink)}
.qtotal{background:var(--goldp);border:2px solid var(--goldb);border-radius:11px;padding:13px 16px;display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.qtl{font-size:12px;font-weight:600;color:var(--gold)}
.qtv{font-family:'Georgia','Times New Roman',serif;font-size:28px;font-weight:600;color:var(--gold)}
.actbtns{display:flex;gap:9px;flex-wrap:wrap}
/* SLIDESHOW */
.sslay{display:none;position:fixed;inset:0;background:#0A1220;z-index:1000;flex-direction:column}
.sslay.open{display:flex}
.sstop{display:flex;align-items:center;justify-content:space-between;padding:12px 20px;border-bottom:1px solid rgba(255,255,255,.07)}
.sstitle{font-family:'Georgia','Times New Roman',serif;font-size:18px;color:#fff;font-weight:400}
.ssctrls{display:flex;align-items:center;gap:8px}
.ssbtn{background:rgba(255,255,255,.08);border:none;color:#fff;padding:6px 13px;border-radius:6px;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;font-size:12px;cursor:pointer;transition:background .15s}
.ssbtn:hover{background:rgba(255,255,255,.15)}
.ssbtn.cl{background:rgba(176,48,32,.3);border:1px solid rgba(176,48,32,.35)}
.sscnt{font-size:12px;color:rgba(255,255,255,.3)}
.ssslides{flex:1;position:relative;overflow:hidden}
.ssslide{display:none;position:absolute;inset:0;flex-direction:column;justify-content:center}
.ssslide.on{display:flex;animation:ssi .28s ease both}
@keyframes ssi{from{opacity:0;transform:translateX(16px)}to{opacity:1;transform:translateX(0)}}
.ssslide.title{background:linear-gradient(135deg,#1A2840,#2C3E5E 60%,#1A3550);align-items:center;text-align:center;padding:48px}
.ss-tn{font-family:'Georgia','Times New Roman',serif;font-size:clamp(30px,6vw,62px);font-weight:300;color:#fff;line-height:1;margin-bottom:10px}
.ss-tn em{font-style:italic;color:var(--goldb)}
.ss-dates{font-size:14px;color:rgba(255,255,255,.45);letter-spacing:.06em}
.ss-client{margin-top:14px;font-size:13px;color:rgba(255,255,255,.3)}
.ss-orn{font-size:50px;opacity:.06;position:absolute;right:40px;bottom:40px;font-family:'Georgia','Times New Roman',serif;font-style:italic;color:#fff;user-select:none}
.ssslide.dayside{background:#0D1A2E;padding:38px 50px}
.ss-dh{font-size:10px;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:var(--goldb);margin-bottom:6px}
.ss-dt{font-family:'Georgia','Times New Roman',serif;font-size:clamp(20px,4vw,36px);font-weight:400;color:#fff;margin-bottom:16px}
.ss-items-grid{display:flex;flex-direction:column;gap:10px;overflow:auto;max-height:calc(100vh - 210px)}
.ss-item{display:flex;gap:11px;align-items:flex-start}
.ss-iimg{width:74px;height:52px;border-radius:6px;object-fit:cover;flex-shrink:0;background:rgba(255,255,255,.05)}
.ss-itype{font-size:9px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--goldb);margin-bottom:2px}
.ss-iname{font-size:14px;font-weight:500;color:#fff}
.ss-idesc{font-size:11px;color:rgba(255,255,255,.4);font-weight:300}
.ss-itime{font-size:10px;color:rgba(255,255,255,.3);margin-top:1px}
.ssslide.imgslide{padding:0;overflow:hidden}
.ss-imgfull{width:100%;height:100%;object-fit:cover}
.ss-imgcap{position:absolute;bottom:0;left:0;right:0;padding:18px 40px;background:linear-gradient(transparent,rgba(0,0,0,.75));color:#fff}
.ss-ict{font-family:'Georgia','Times New Roman',serif;font-size:24px;font-weight:400;color:#fff}
.ss-ics{font-size:12px;color:rgba(255,255,255,.55);margin-top:2px}
.ss-hotel-label{font-size:10px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;margin-bottom:6px}
.ssslide.sumslide{background:linear-gradient(135deg,#1A2840,#07101E);align-items:center;text-align:center;padding:48px}
.ss-stitle{font-family:'Georgia','Times New Roman',serif;font-size:30px;font-weight:300;color:#fff;margin-bottom:18px}
.ss-stotal{font-family:'Georgia','Times New Roman',serif;font-size:50px;font-weight:300;color:var(--goldb);margin-bottom:5px}
/* PRINT */
@media print{
  .topbar,.snav,.actbtns,.sslay,.cost-sidebar,.toast-wrap,#itinPrintOverlay>div:first-child{display:none!important}
  .stage{display:block!important}
  body{background:#fff}
  .card,.qsec,.fcard{box-shadow:none!important;break-inside:avoid}
  .s4-layout{display:block!important}
  #itinPrintOverlay{position:static!important;display:block!important;overflow:visible!important}
}
@media(max-width:760px){
  .gr.g2,.gr.g3,.gr.g4{grid-template-columns:1fr}
  .fg.full{grid-column:1}
  .tsteps{display:none}
  .shell{padding:18px 12px 60px}
  .s4-layout{flex-direction:column}
  .cost-sidebar{width:100%;position:static}
  .ssslide.dayside{padding:26px 20px}
}
</style>

</head>
<body>

<div class="topbar">
  <div class="tlogo">Atlas<em>.</em></div>
  <div class="tsteps">
    <div class="ts active" data-stage="0">Welcome</div>
    <div class="ts" data-stage="1">Contacts</div>
    <div class="ts" data-stage="2">Trip</div>
    <div class="ts" data-stage="3">Flights</div>
    <div class="ts" data-stage="4">Itinerary</div>
    <div class="ts" data-stage="5">Quote</div>
  </div>
  <div class="asdot" id="asDot" title="Autosave"></div>
</div>
<div class="toast-wrap" id="toastWrap"></div>

<!-- S0 WELCOME -->

<div class="stage active" id="s0">
  <div class="welcome"><div class="wcard">
    <div class="wbadge">Travel Agent Suite</div>
    <h1 class="wtitle">Build <em>unforgettable</em><br>itineraries</h1>
    <p class="wsub">Timezone-aware flights, conflict detection, live schedule view, meal planning, PDF quotes and client slideshows.</p>
    <div class="wfeats">
      <div class="wf"><div class="wfd"></div>Autosave</div>
      <div class="wf"><div class="wfd"></div>Conflict detection</div>
      <div class="wf"><div class="wfd"></div>Hotels always first</div>
      <div class="wf"><div class="wfd"></div>Meal planning</div>
      <div class="wf"><div class="wfd"></div>Cost sidebar</div>
      <div class="wf"><div class="wfd"></div>PDF + Slideshow</div>
    </div>
    <button class="btn btn-g" style="font-size:15px;padding:12px 34px" id="btnStart">Start New Itinerary →</button>
    <div style="display:flex;gap:8px;justify-content:center;margin-top:10px">
      <button class="btn btn-ghost btn-sm" id="btnExport">↓ Export Session</button>
      <label class="btn btn-ghost btn-sm" style="cursor:pointer">↑ Import Session<input type="file" accept=".json" id="importFile" style="display:none" onchange="importState(this.files[0])"></label>
    </div>
  </div></div>
</div>

<!-- S1 CONTACTS -->

<div class="stage" id="s1">
  <div class="shell">
    <div class="sh"><div class="stag">Step 1 of 5</div><div class="stitle">Agent & <em>Client</em> Information</div><div class="ssub">Who's booking and who's travelling?</div></div>
    <div class="verr" id="verr1"></div>
    <div class="card"><div class="ct">🧭 Agent Details</div>
      <div class="gr g2">
        <div class="fg"><div class="fl">Agent Name</div><input class="fi" id="agentName" placeholder="Your full name"></div>
        <div class="fg"><div class="fl">Agency Name</div><input class="fi" id="agencyName" placeholder="e.g. Horizon Travel Co."></div>
        <div class="fg"><div class="fl">Email</div><input class="fi" id="agentEmail" type="email" placeholder="agent@agency.com"></div>
        <div class="fg"><div class="fl">Phone</div><input class="fi" id="agentPhone" type="tel" placeholder="+1 555 000 0000"></div>
        <div class="fg full"><div class="fl">Logo / Website URL</div><input class="fi" id="agentLogo" placeholder="https://…"></div>
      </div>
    </div>
    <div class="card"><div class="ct">👤 Client Details</div>
      <div class="gr g2">
        <div class="fg"><div class="fl">Client Name</div><input class="fi" id="clientName" placeholder="Full name"></div>
        <div class="fg"><div class="fl">Email</div><input class="fi" id="clientEmail" type="email" placeholder="client@email.com"></div>
        <div class="fg"><div class="fl">Phone</div><input class="fi" id="clientPhone" type="tel" placeholder="+1 555 000 0000"></div>
        <div class="fg"><div class="fl">Number of Travelers</div><input class="fi" id="numTravelers" type="number" min="1" value="2"></div>
        <div class="fg full"><div class="fl">Traveler Names</div><input class="fi" id="travelerNames" placeholder="e.g. John Smith, Jane Smith"></div>
        <div class="fg full"><div class="fl">Special Requirements</div><textarea class="ft" id="clientNotes" placeholder="Dietary, accessibility, preferences…"></textarea></div>
      </div>
    </div>
    <div class="snav"><button class="btn btn-ghost" id="s1back">← Back</button><button class="btn btn-p" id="s1next">Trip Details →</button></div>
  </div>
</div>

<!-- S2 TRIP -->

<div class="stage" id="s2">
  <div class="shell">
    <div class="sh"><div class="stag">Step 2 of 5</div><div class="stitle">Trip <em>Information</em></div><div class="ssub">Name the trip and set the dates.</div></div>
    <div class="verr" id="verr2"></div>
    <div class="card"><div class="ct">✈️ Trip Overview</div>
      <div class="gr g2">
        <div class="fg full"><div class="fl">Trip Name</div><input class="fi" id="tripName" placeholder="e.g. Amalfi Coast Dream Escape"></div>
        <div class="fg"><div class="fl">Departure Date</div><input class="fi" id="tripStart" type="date"></div>
        <div class="fg"><div class="fl">Return Date</div><input class="fi" id="tripEnd" type="date"></div>
        <div class="fg"><div class="fl">Duration (auto)</div><input class="fi" id="tripDur" readonly style="background:var(--warm);cursor:default" placeholder="—"></div>
        <div class="fg"><div class="fl">Trip Type</div>
          <select class="fs" id="tripType"><option>Leisure / Holiday</option><option>Honeymoon</option><option>Adventure</option><option>Business + Leisure</option><option>Family Vacation</option><option>Group Tour</option><option>Cruise</option><option>Cultural</option><option>Other</option></select>
        </div>
        <div class="fg full"><div class="fl">Destination(s)</div><input class="fi" id="tripDest" placeholder="e.g. Rome, Positano, Capri"></div>
        <div class="fg full"><div class="fl">Description / Theme</div><textarea class="ft" id="tripDesc" placeholder="Overview, highlights, client expectations…"></textarea></div>
      </div>
    </div>
    <div class="snav"><button class="btn btn-ghost" id="s2back">← Back</button><button class="btn btn-p" id="s2next">Flights →</button></div>
  </div>
</div>

<!-- S3 FLIGHTS -->

<div class="stage" id="s3">
  <div class="shell">
    <div class="sh"><div class="stag">Step 3 of 5</div><div class="stitle">Flight <em>Details</em></div><div class="ssub">Outbound & return pre-loaded. Duration auto-calculates per timezone. Add connecting legs as needed.</div></div>
    <div id="flightsWrap"></div>
    <button class="btn-dash" id="addFlightBtn">＋ Add Connecting Flight</button>
    <div class="snav"><button class="btn btn-ghost" id="s3back">← Back</button><button class="btn btn-p" id="s3next">Build Itinerary →</button></div>
  </div>
</div>

<canvas id="paletteCanvas" width="40" height="40"></canvas>

<div class="retime-ghost" id="retimeGhost"></div>
<!-- S4 ITINERARY -->
<div class="stage" id="s4">
  <div class="shell wide">
    <div class="sh" style="display:flex;align-items:flex-start;justify-content:space-between;flex-wrap:wrap;gap:10px">
      <div><div class="stag">Step 4 of 5</div><div class="stitle">Day-by-Day <em>Itinerary</em></div><div class="ssub">Click a day to edit. Hotels are always pinned first. Shortcuts: ← → days, N/H/T/M add items.</div></div>
    </div>
    <div class="s4-layout">
      <div class="s4-main">
        <div id="weekWrap"></div>
        <div class="dfocus" id="dfocus">
          <div class="dfhdr">
            <div class="dftitle" id="dftitle">—</div>
            <div style="display:flex;gap:6px;flex-wrap:wrap">
              <button class="btn btn-ghost btn-sm" id="prevDayBtn">← Prev</button>
              <button class="btn btn-ghost btn-sm" id="nextDayBtn">Next →</button>
              <button class="btn btn-ghost btn-sm" id="closeFocusBtn">✕ Close</button>
            </div>
          </div>
          <div class="tz-banner" id="tzBanner" style="display:none">
            🌐 Local timezone: <span id="tzBannerLabel">—</span>
            &nbsp;·&nbsp; All times shown in destination local time
          </div>
          <div class="unsched" id="unschedWrap" style="display:none">
            <div style="font-size:10px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--soft);margin-bottom:6px">⏳ Unscheduled Items</div>
            <div id="unschedList"></div>
          </div>
          <div id="focusForms"></div>
          <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px">
            <button class="btn-dash" id="addHotelBtn">＋ Hotel</button>
            <button class="btn-dash" id="addActivityBtn">＋ Activity</button>
            <button class="btn-dash" id="addTransportBtn">＋ Transport</button>
            <button class="btn-dash" id="addMiscBtn">＋ Misc</button>
            <button class="btn-dash" id="addMealBtn">＋ Meal</button>
          </div>
          <div class="card">
            <div class="ct" id="tlTitle">⏱ Day Schedule</div>
            <div class="tl" id="focusTl"></div>
          </div>
          <div class="card" style="margin-top:10px">
            <div class="ct">📝 Day Notes</div>
            <textarea class="ft" id="dayNotes" placeholder="Tips, reminders, confirmation numbers…"></textarea>
          </div>
        </div>
      </div>
      <div class="cost-sidebar" id="costSidebar" style="display:none">
        <div class="csb">
          <div class="csb-title">💰 Running Total</div>
          <div id="csbRows"></div>
          <div class="csb-total"><span>Total</span><span id="csbTotal">—</span></div>
          <div style="font-size:10px;color:var(--soft);margin-top:5px" id="csbPP"></div>
        </div>
        <div class="csb">
          <div class="csb-title">⌨ Shortcuts</div>
          <div style="font-size:11px;color:var(--mid);line-height:1.9">
            ← → prev / next day<br>N — activity<br>H — hotel<br>T — transport<br>M — meal<br>Esc — close day
          </div>
        </div>
      </div>
    </div>
    <div class="snav"><button class="btn btn-ghost" id="s4back">← Back</button><button class="btn btn-p" id="s4next">Build Quote →</button></div>
  </div>
</div>

<!-- S5 QUOTE -->

<div class="stage" id="s5">
  <div class="shell">
    <div class="sh"><div class="stag">Step 5 of 5</div><div class="stitle">Quote & <em>Presentation</em></div><div class="ssub">Set currency, review, then export PDF or launch the client slideshow.</div></div>
    <div class="card" style="display:flex;align-items:center;gap:11px;flex-wrap:wrap">
      <span style="font-size:13px;font-weight:500">💱 Currency:</span>
      <select class="fs" id="currency" style="width:155px">
        <option value="USD">USD — US Dollar</option><option value="EUR">EUR — Euro</option>
        <option value="GBP">GBP — British Pound</option><option value="CAD">CAD — Canadian Dollar</option>
        <option value="AUD">AUD — Australian Dollar</option><option value="JPY">JPY — Japanese Yen</option>
        <option value="MXN">MXN — Mexican Peso</option><option value="AED">AED — UAE Dirham</option>
        <option value="CHF">CHF — Swiss Franc</option><option value="BRL">BRL — Brazilian Real</option>
        <option value="SGD">SGD — Singapore Dollar</option><option value="INR">INR — Indian Rupee</option>
      </select>
      <span style="font-size:13px;font-weight:500">Rate (1 USD =):</span>
      <input class="fi" id="exchRate" type="number" step="0.001" value="1" style="width:78px">
    </div>
    <div id="quoteOut"></div>
    <div class="actbtns">
      <button class="btn btn-p" id="btnPrintQuote">📄 Export PDF Quote</button>
      <button class="btn btn-p" id="btnPrintItin" style="background:#3A6B4A">📋 PDF Itinerary Summary</button>
      <button class="btn btn-g" id="btnSlideshow">▶ Present to Client</button>
      <button class="btn btn-ghost" id="s5back">← Edit Itinerary</button>
    </div>
  </div>
</div>

<!-- SLIDESHOW -->

<div class="sslay" id="sslay">
  <div class="sstop">
    <div class="sstitle" id="sstrip">—</div>
    <div class="ssctrls">
      <span class="sscnt" id="sscnt">1/1</span>
      <button class="ssbtn" id="ssPrev">← Prev</button>
      <button class="ssbtn" id="ssNext">Next →</button>
      <button class="ssbtn cl" id="ssClose">✕ Close</button>
    </div>
  </div>
  <div class="ssslides" id="ssslides"></div>
</div>

<script>
// ═══════ TIMEZONE ═══════
const TZ=['Pacific/Honolulu','America/Anchorage','America/Los_Angeles','America/Phoenix','America/Denver','America/Chicago','America/New_York','America/Halifax','America/Sao_Paulo','America/Argentina/Buenos_Aires','Atlantic/Azores','Europe/London','Europe/Paris','Europe/Berlin','Europe/Rome','Europe/Madrid','Europe/Amsterdam','Europe/Lisbon','Europe/Istanbul','Europe/Moscow','Asia/Dubai','Asia/Kolkata','Asia/Bangkok','Asia/Singapore','Asia/Hong_Kong','Asia/Shanghai','Asia/Tokyo','Asia/Seoul','Australia/Sydney','Australia/Melbourne','Australia/Perth','Pacific/Auckland','Africa/Cairo','Africa/Johannesburg','Africa/Lagos','America/Toronto','America/Vancouver','America/Mexico_City','America/Bogota','America/Lima','America/Cancun','Asia/Bali','Asia/Manila','Asia/Kuala_Lumpur'];

function tzShort(tz){try{return new Intl.DateTimeFormat('en',{timeZone:tz,timeZoneName:'short'}).formatToParts(new Date()).find(p=>p.type==='timeZoneName')?.value||'';}catch(e){return '';}}
function tzLabel(tz){return tz.split('/').pop().replace(/_/g,' ')+' ('+tzShort(tz)+')';}

function makeTzField(initTz,onChange){
  const wrap=document.createElement('div'); wrap.className='tz-wrap';
  const inp=document.createElement('input'); inp.className='tz-inp'; inp.placeholder='Search timezone…';
  inp.value=initTz?tzLabel(initTz):''; inp.dataset.tz=initTz||'';
  const dd=document.createElement('div'); dd.className='tz-dd';
  let hi=-1;
  const fill=q=>{
    dd.innerHTML=''; hi=-1;
    TZ.filter(t=>tzLabel(t).toLowerCase().includes(q.toLowerCase())||t.toLowerCase().includes(q.toLowerCase())).slice(0,16).forEach(t=>{
      const o=document.createElement('div'); o.className='tz-opt'; o.textContent=tzLabel(t); o.dataset.tz=t; dd.appendChild(o);
    });
  };
  inp.addEventListener('focus',()=>{fill(inp.value);dd.classList.add('open');});
  inp.addEventListener('input',()=>{fill(inp.value);dd.classList.add('open');});
  inp.addEventListener('blur',()=>setTimeout(()=>dd.classList.remove('open'),200));
  inp.addEventListener('keydown',e=>{
    const opts=dd.querySelectorAll('.tz-opt');
    if(e.key==='ArrowDown'){hi=Math.min(hi+1,opts.length-1);opts.forEach((o,i)=>o.classList.toggle('hi',i===hi));e.preventDefault();}
    else if(e.key==='ArrowUp'){hi=Math.max(hi-1,0);opts.forEach((o,i)=>o.classList.toggle('hi',i===hi));e.preventDefault();}
    else if(e.key==='Enter'&&hi>=0){opts[hi].dispatchEvent(new MouseEvent('mousedown'));}
  });
  dd.addEventListener('mousedown',e=>{
    const o=e.target.closest('.tz-opt'); if(!o)return;
    inp.value=o.textContent; inp.dataset.tz=o.dataset.tz;
    dd.classList.remove('open'); onChange(o.dataset.tz); e.preventDefault();
  });
  wrap.appendChild(inp); wrap.appendChild(dd); return wrap;
}

// ═══════ STATE ═══════
const S={currentStage:0,currentDay:0,focusOpen:false,flights:[],days:[],fSeq:0,iSeq:0,palettes:{},globalPalette:null};

const $=id=>document.getElementById(id);
const gv=id=>{const e=$(id);return e?e.value.trim():'';};
const sv=(id,v)=>{const e=$(id);if(e)e.value=v||'';};
const esc=s=>(s||'').replace(/&/g,'&amp;').replace(/"/g,'&quot;').replace(/</g,'&lt;');

// Debounce map
const DM={};
const debounce=(k,fn,ms=200)=>{clearTimeout(DM[k]);DM[k]=setTimeout(fn,ms);};

// Toast
function toast(msg,type,dur=2600){
  const w=$('toastWrap'),t=document.createElement('div');
  t.className='toast'+(type?' '+type:''); t.textContent=msg; w.appendChild(t);
  requestAnimationFrame(()=>t.classList.add('show'));
  setTimeout(()=>{t.classList.remove('show');setTimeout(()=>t.remove(),350);},dur);
}

// ═══════ STAGE NAV ═══════
function go(n){
  if(n>S.currentStage&&!validateStage(S.currentStage))return;
  S.currentStage=n;
  document.querySelectorAll('.stage').forEach((s,i)=>s.classList.toggle('active',i===n));
  document.querySelectorAll('.ts').forEach((t,i)=>{t.classList.remove('active','done');if(i===n)t.classList.add('active');else if(i<n)t.classList.add('done');});
  if(n===4){renderWeek();$('costSidebar').style.display='';updateCostSidebar();}
  if(n===5)buildQuote();
  window.scrollTo(0,0);
}

function validateStage(n){
  const e=$('verr'+n); if(!e)return true;
  let msg='';
  if(n===1){if(!gv('agentName'))msg='Agent name required.';else if(!gv('clientName'))msg='Client name required.';}
  if(n===2){if(!gv('tripName'))msg='Trip name required.';else if(!gv('tripStart')||!gv('tripEnd'))msg='Both dates required.';else if(new Date(gv('tripStart'))>new Date(gv('tripEnd')))msg='Return must be after departure.';}
  if(msg){e.textContent=msg;e.classList.add('show');toast(msg,'error');return false;}
  e.classList.remove('show'); return true;
}

// ═══════ DATES ═══════
function syncDates(){
  const s=gv('tripStart'),e=gv('tripEnd'); if(!s||!e)return;
  const sd=new Date(s),ed=new Date(e),nights=Math.round((ed-sd)/86400000);
  if(nights<0)return;
  sv('tripDur',nights+' night'+(nights!==1?'s':'')+' / '+(nights+1)+' days');
  const old=S.days.slice();
  S.days=[];
  for(let i=0;i<nights+1;i++){
    const d=new Date(sd);d.setDate(d.getDate()+i);
    S.days.push({date:d,items:old[i]?old[i].items:[],notes:old[i]?old[i].notes:''});
  }
  injectFlightDays(); renderWeek(); schedSave();
}

// ═══════ FLIGHTS ═══════
function addFlight(lbl){
  S.flights.push({id:S.fSeq++,label:lbl,airline:'',num:'',cls:'Economy',dep:'',arr:'',depDT:'',arrDT:'',depTZ:'',arrTZ:'',duration:'',terminal:'',ref:'',bag:'',price:0,notes:''});
  renderFlights();
}

const CLS=['Economy','Premium Economy','Business','First Class'];
const TRANSPORT_MODES=['Car / Van','Taxi / Rideshare','Train','Bus / Coach','Ferry','Boat','Cruise','Sightseeing Excursion','Walking / Cycling','Private Transfer','Other'];
const IMG_TRANSPORT=new Set(['Boat','Ferry','Cruise','Sightseeing Excursion']);
const ACT_CATS=['Dining','Culture','Adventure','Sightseeing','Shopping','Nightlife','Wellness','Nature','Water','Other'];
const MEAL_TYPES=['🍳 Breakfast','🥗 Lunch','🍽️ Dinner'];
const CUISINE=['Italian','Japanese','French','Mediterranean','Mexican','Indian','Thai','American','Seafood','Local','Other'];
const DAYNAMES=['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
const ICONS={flight:'✈',hotel:'🏨',activity:'🎯',transport:'🚗',misc:'📌',meal:'🍽️'};

function renderFlights(){
  const wrap=$('flightsWrap'); wrap.innerHTML='';
  S.flights.forEach(f=>{
    const div=document.createElement('div'); div.className='fcard'; div.dataset.fid=f.id;
    const clsOpts=CLS.map(c=>`<option${c===f.cls?' selected':''}>${c}</option>`).join('');
    div.innerHTML=`
      <div class="fhdr">
        <div class="flbl">✈ ${esc(f.label)} Flight <span class="fdur-badge" id="fdur${f.id}">${f.duration?'⏱ '+f.duration:''}</span></div>
        <button class="btn-ico del" data-del-flight="${f.id}">✕</button>
      </div>
      <div class="gr g3" style="margin-bottom:10px">
        <div class="fg"><div class="fl">Airline</div><input class="fi" placeholder="American Airlines" value="${esc(f.airline)}" data-fk="airline"></div>
        <div class="fg"><div class="fl">Flight No.</div><input class="fi" placeholder="AA 201" value="${esc(f.num)}" data-fk="num"></div>
        <div class="fg"><div class="fl">Class</div><select class="fs" data-fk="cls">${clsOpts}</select></div>
      </div>
      <div class="gr g2" style="margin-bottom:10px">
        <div class="fg"><div class="fl">Departure Airport</div><input class="fi" placeholder="JFK — New York" value="${esc(f.dep)}" data-fk="dep"></div>
        <div class="fg"><div class="fl">Arrival Airport</div><input class="fi" placeholder="FCO — Rome" value="${esc(f.arr)}" data-fk="arr"></div>
      </div>
      <div class="gr g2 tz-row-${f.id}" style="margin-bottom:10px"></div>
      <div class="gr g2" style="margin-bottom:10px">
        <div class="fg"><div class="fl">Departure Date & Time (local)</div><input class="fi" type="datetime-local" value="${esc(f.depDT)}" data-fk="depDT"></div>
        <div class="fg"><div class="fl">Arrival Date & Time (local)</div><input class="fi" type="datetime-local" value="${esc(f.arrDT)}" data-fk="arrDT"></div>
      </div>
      <div class="gr g4" style="margin-bottom:10px">
        <div class="fg"><div class="fl">Terminal</div><input class="fi" placeholder="T4" value="${esc(f.terminal)}" data-fk="terminal"></div>
        <div class="fg"><div class="fl">Booking Ref</div><input class="fi" placeholder="XY7Z9A" value="${esc(f.ref)}" data-fk="ref"></div>
        <div class="fg"><div class="fl">Baggage</div><input class="fi" placeholder="23kg" value="${esc(f.bag)}" data-fk="bag"></div>
        <div class="fg"><div class="fl">Price (group)</div><input class="fi" type="number" placeholder="0.00" step="0.01" min="0" value="${f.price||''}" data-fk="price" data-num="1"></div>
      </div>
      <div class="fg"><div class="fl">Notes</div><input class="fi" placeholder="Meal, seat, layover…" value="${esc(f.notes)}" data-fk="notes"></div>`;
    // Add TZ fields
    const tzRow=div.querySelector('.tz-row-'+f.id);
    ['dep','arr'].forEach(side=>{
      const fg=document.createElement('div'); fg.className='fg';
      fg.innerHTML=`<div class="fl">${side==='dep'?'Departure':'Arrival'} Timezone</div>`;
      const tzF=makeTzField(side==='dep'?f.depTZ:f.arrTZ,tz=>{
        const fo=S.flights.find(x=>x.id===f.id); if(!fo)return;
        fo[side+'TZ']=tz; calcFlightDur(f.id); injectFlightDays();
      });
      fg.appendChild(tzF); tzRow.appendChild(fg);
    });
    wrap.appendChild(div);
  });
}

// Flight input delegation — safe, no form rebuild
$('flightsWrap')&&$('flightsWrap').addEventListener('input',e=>{
  const card=e.target.closest('[data-fid]'); if(!card)return;
  const fid=parseInt(card.dataset.fid), fk=e.target.dataset.fk; if(!fk||isNaN(fid))return;
  const f=S.flights.find(x=>x.id===fid); if(!f)return;
  f[fk]=e.target.dataset.num?parseFloat(e.target.value)||0:e.target.value;
  if(fk==='depDT'||fk==='arrDT') debounce('fdur'+fid,()=>{calcFlightDur(fid);injectFlightDays();});
  else debounce('fother'+fid,()=>injectFlightDays());
  schedSave();
});
$('flightsWrap')&&$('flightsWrap').addEventListener('click',e=>{
  const d=e.target.closest('[data-del-flight]'); if(!d)return;
  S.flights=S.flights.filter(f=>f.id!==parseInt(d.dataset.delFlight));
  renderFlights(); injectFlightDays(); schedSave();
});

function calcFlightDur(id){
  const f=S.flights.find(f=>f.id===id); if(!f||!f.depDT||!f.arrDT)return;
  function localToUTC(dtStr,tz){
    if(!dtStr)return NaN;
    const d=new Date(dtStr); if(!tz)return d.getTime();
    try{
      const fmt=new Intl.DateTimeFormat('en-CA',{timeZone:tz,year:'numeric',month:'2-digit',day:'2-digit',hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:false});
      const pts=fmt.formatToParts(d).reduce((a,p)=>(a[p.type]=p.value,a),{});
      const tzMs=new Date(`${pts.year}-${pts.month}-${pts.day}T${pts.hour}:${pts.minute}:${pts.second}`).getTime();
      return d.getTime()+(d.getTime()-tzMs);
    }catch(e){return d.getTime();}
  }
  const mins=Math.round((localToUTC(f.arrDT,f.arrTZ)-localToUTC(f.depDT,f.depTZ))/60000);
  if(mins<=0){f.duration='';const el=$('fdur'+id);if(el)el.textContent='';return;}
  const h=Math.floor(mins/60),m=mins%60;
  f.duration=h+'h'+(m?' '+m+'m':'');
  const el=$('fdur'+id); if(el)el.textContent='⏱ '+f.duration;
}

const sameDay=(a,b)=>a.getFullYear()===b.getFullYear()&&a.getMonth()===b.getMonth()&&a.getDate()===b.getDate();

function injectFlightDays(){
  if(!S.days.length)return;
  S.days.forEach(d=>{d.items=d.items.filter(it=>!it._af);});
  S.flights.forEach(f=>{
    if(!f.depDT)return;
    const dep=new Date(f.depDT), di=S.days.findIndex(d=>sameDay(d.date,dep)); if(di<0)return;
    const t=dep.toTimeString().slice(0,5),arr=f.arrDT?new Date(f.arrDT):null;
    S.days[di].items.push({id:'af'+f.id,type:'flight',_af:true,
      name:(f.airline||'Flight')+' '+(f.num||'')+' → '+f.arr,
      time:t,endTime:arr&&sameDay(dep,arr)?arr.toTimeString().slice(0,5):'',
      duration:f.duration,desc:f.cls+(f.ref?' · '+f.ref:'')+(f.terminal?' · '+f.terminal:''),
      price:0,ipp:'group',img:'',link:''});
  });
  if(S.focusOpen)renderTimeline();
  renderWeek();
}

// ═══════ CONFLICT DETECTION ═══════
const t2m=t=>{if(!t)return null;const[h,m]=t.split(':').map(Number);return h*60+m;};
function getConflicts(items){
  const set=new Set();
  const timed=items.filter(it=>it.time&&it.endTime&&it.type!=='hotel'&&!it._af);
  for(let i=0;i<timed.length;i++)for(let j=i+1;j<timed.length;j++){
    const a=timed[i],b=timed[j];
    const as=t2m(a.time),ae=t2m(a.endTime),bs=t2m(b.time),be=t2m(b.endTime);
    if(as!==null&&ae!==null&&bs!==null&&be!==null&&as<be&&ae>bs){set.add(a.id);set.add(b.id);}
  }
  return set;
}

// ═══════ SORT ═══════
function sortItems(a,b){
  if(a.type==='hotel'&&b.type!=='hotel')return-1;
  if(b.type==='hotel'&&a.type!=='hotel')return 1;
  if(!a.time&&!b.time)return 0; if(!a.time)return 1; if(!b.time)return-1;
  return a.time.localeCompare(b.time);
}

// ═══════ WEEK GRID ═══════
function dayTotal(idx){
  if(!S.days[idx])return 0;
  const t=parseInt(gv('numTravelers'))||1;
  return S.days[idx].items.filter(it=>!it._af&&!it._hs&&(it.price||0)>0).reduce((s,it)=>s+(it.ipp==='person'?(it.price||0)*t:(it.price||0)),0);
}

function renderWeek(){
  if(!S.days.length)return;
  const wrap=$('weekWrap'); wrap.innerHTML='';
  for(let w=0;w<S.days.length;w+=7){
    const week=S.days.slice(w,Math.min(w+7,S.days.length)),cols=week.length;
    const grid=document.createElement('div'); grid.className='wgrid'; grid.style.marginBottom='9px';
    const hdr=document.createElement('div'); hdr.className='whdr'; hdr.style.gridTemplateColumns=`repeat(${cols},1fr)`;
    week.forEach(d=>{const c=document.createElement('div');c.className='whc';c.textContent=DAYNAMES[d.date.getDay()]+' '+d.date.toLocaleDateString('en-US',{month:'short',day:'numeric'});hdr.appendChild(c);});
    grid.appendChild(hdr);
    const row=document.createElement('div'); row.className='wrow'; row.style.gridTemplateColumns=`repeat(${cols},1fr)`;
    week.forEach((d,i)=>{
      const gi=w+i,focused=S.focusOpen&&gi===S.currentDay,conflicts=getConflicts(d.items),tot=dayTotal(gi);
      const cell=document.createElement('div'); cell.className='wc'+(focused?' focused':''); cell.dataset.dayIdx=gi;
      cell.innerHTML=`<div class="wcd"><span>Day ${gi+1}</span>${tot>0?`<span class="wcc">${fmt(tot)}</span>`:''}</div>`;
      d.items.slice().sort(sortItems).slice(0,3).forEach(it=>{
        const ev=document.createElement('div'); ev.className='wev ev-'+(conflicts.has(it.id)?'conflict':it.type);
        ev.textContent=(it.time?it.time+' ':'')+it.name; cell.appendChild(ev);
      });
      if(d.items.length>3){const m=document.createElement('div');m.className='ev-more';m.textContent='+' +(d.items.length-3)+' more';cell.appendChild(m);}
      row.appendChild(cell);
    });
    grid.appendChild(row); wrap.appendChild(grid);
    row.addEventListener('click',e=>{const c=e.target.closest('[data-day-idx]');if(c)focusDay(parseInt(c.dataset.dayIdx));});
  }
}

// ═══════ COST SIDEBAR ═══════
function updateCostSidebar(){
  const rows=$('csbRows'); if(!rows)return;
  let grand=0,html='';
  const fT=S.flights.reduce((s,f)=>s+(f.price||0),0);
  if(fT>0){html+=`<div class="csb-row"><span>Flights</span><span>${fmt(fT)}</span></div>`;grand+=fT;}
  S.days.forEach((d,i)=>{const t=dayTotal(i);if(t>0){html+=`<div class="csb-row"><span style="font-size:10px">Day ${i+1}</span><span>${fmt(t)}</span></div>`;grand+=t;}});
  rows.innerHTML=html||'<div style="font-size:11px;color:var(--soft)">No costs yet</div>';
  $('csbTotal').textContent=fmt(grand);
  const pax=parseInt(gv('numTravelers'))||1;
  $('csbPP').textContent=pax>1?fmt(grand/pax)+' per person':'';
}

// ═══════ DAY FOCUS ═══════
function focusDay(idx){
  S.currentDay=idx; S.focusOpen=true;
  $('dfocus').classList.add('open');
  $('costSidebar').style.display='';
  const d=S.days[idx];
  $('dftitle').innerHTML=`Day ${idx+1} — <em>${d.date.toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric'})}</em>`;
  $('dayNotes').value=d.notes||'';
  updateTzBanner();
  buildItemForms(idx);
  renderTimeline();
  renderWeek();
  updateCostSidebar();
  $('dfocus').scrollIntoView({behavior:'smooth',block:'start'});
}
function closeFocus(){S.focusOpen=false;$('dfocus').classList.remove('open');$('costSidebar').style.display='none';renderWeek();}

// ═══════ ITEMS — STABLE FORM BUILD ═══════
// KEY FIX: buildItemForms only called on day switch or item add/remove.
// Individual field changes update S.days[].items[] directly without rebuilding forms.

function mkItem(type){
  return{id:'i'+(S.iSeq++),type,name:'',time:'',endTime:'',duration:'',desc:'',price:0,ipp:'group',
    img:'',link:'',cats:[],transportMode:'Car / Van',origin:'',dest:'',
    hotelNights:1,checkIn:'14:00',checkOut:'11:00',roomType:'',hotelImg:'',hotelLink:'',
    mealType:'🍳 Breakfast',cuisine:'Local',restaurant:'',resTime:'',locked:false};
}

function addItem(dayIdx,type){
  if(!S.days[dayIdx])return;
  S.days[dayIdx].items.push(mkItem(type));
  buildItemForms(dayIdx);
  renderTimeline(); renderWeek(); updateCostSidebar(); schedSave();
}
function removeItem(dayIdx,id){
  S.days[dayIdx].items=S.days[dayIdx].items.filter(it=>it.id!==id);
  S.days.forEach(d=>{d.items=d.items.filter(it=>it._hs!==id);});
  buildItemForms(dayIdx); renderTimeline(); renderWeek(); updateCostSidebar(); schedSave();
}
function dupItem(dayIdx,id){
  const src=S.days[dayIdx].items.find(i=>i.id===id); if(!src)return;
  S.days[dayIdx].items.push({...src,id:'i'+(S.iSeq++),name:(src.name||'')+'  (copy)',cats:[...(src.cats||[])]});
  buildItemForms(dayIdx); renderTimeline(); renderWeek(); updateCostSidebar(); schedSave();
}

// Applies hotel span to subsequent days
function applyHotelSpan(fromDay,itemId){
  const it=S.days[fromDay].items.find(i=>i.id===itemId); if(!it||it.type!=='hotel')return;
  S.days.forEach(d=>{d.items=d.items.filter(i=>i._hs!==itemId);});
  const nights=it.hotelNights||1;
  for(let d=fromDay+1;d<Math.min(fromDay+nights,S.days.length);d++){
    S.days[d].items.push({id:'hs'+itemId+'d'+d,type:'hotel',_hs:itemId,
      name:it.name+(nights>1?' (night '+(d-fromDay+1)+')':''),time:'',endTime:'',duration:'',
      desc:d===fromDay+nights-1?'Check-out: '+(it.checkOut||'11:00'):(it.desc||''),
      price:0,ipp:'group',img:'',link:'',hotelNights:0});
  }
}

// Recalc duration when time fields change
function recalcDuration(dayIdx,id){
  const it=S.days[dayIdx].items.find(i=>i.id===id); if(!it||!it.time||!it.endTime){return;}
  let mins=t2m(it.endTime)-t2m(it.time); if(mins<0)mins+=1440;
  const h=Math.floor(mins/60),m=mins%60;
  it.duration=(h>0?h+'h ':'')+(m>0?m+'m':'');
  // Update duration label without rebuilding form
  const durEl=document.getElementById('dur_'+id);
  if(durEl) durEl.textContent=it.duration?'⏱ '+it.duration:'';
}

// buildItemForms: called only on add/remove/duplicate/day-switch — NOT on every keystroke
function buildItemForms(dayIdx){
  const d=S.days[dayIdx]; if(!d)return;
  const wrap=$('focusForms');
  const editable=d.items.filter(it=>!it._af&&!it._hs);
  const conflicts=getConflicts(d.items);

  // Unscheduled bucket
  const unsched=editable.filter(it=>it.type!=='hotel'&&!it.time);
  const uw=$('unschedWrap');
  if(unsched.length){uw.style.display='';$('unschedList').innerHTML=unsched.map(it=>`<span style="font-size:12px;background:var(--border);border-radius:5px;padding:2px 8px;margin:2px;display:inline-block">${esc(it.name)||'(unnamed)'}</span>`).join('');}
  else uw.style.display='none';

  if(!editable.length){wrap.innerHTML='<div style="color:var(--soft);font-size:13px;padding:10px 0">No items yet. Add using the buttons below.</div>';return;}

  // Build form DOM fresh — only happens on structural changes, not keystrokes
  wrap.innerHTML='';
  editable.forEach(it=>wrap.appendChild(buildOneItemForm(it,dayIdx,conflicts)));
}

function buildOneItemForm(it,dayIdx,conflicts){
  const isConflict=conflicts.has(it.id);
  const BLBL={hotel:'Hotel / Accommodation',activity:'Activity',transport:'Transport',misc:'Misc / Note',meal:'Meal'};
  const BCL={hotel:'ib-hotel',activity:'ib-activity',transport:'ib-transport',misc:'ib-misc',meal:'ib-meal'};
  const div=document.createElement('div');
  div.className='icard'+(isConflict?' conflict':'');
  div.dataset.dayIdx=dayIdx; div.dataset.itemId=it.id; div.dataset.itemType=it.type;

  // Header
  div.innerHTML=`<div class="icard-hdr">
    <div style="display:flex;align-items:center;gap:7px">
      <span class="ibadge ${BCL[it.type]||'ib-misc'}">${BLBL[it.type]||it.type}</span>
      ${isConflict?'<span class="cbadge">⚠ Conflict</span>':''}
      ${it.locked?'<span class="lock-badge">🔒 Locked</span>':''}
    </div>
    <div class="ic-acts">
      <button class="btn-ico lock-btn${it.locked?' locked':''}" data-lock title="${it.locked?'Unlock time':'Lock time'}">${it.locked?'🔒':'🔓'}</button>
      <button class="btn-ico" data-dup title="Duplicate">⧉</button>
      <button class="btn-ico del" data-del title="Remove">✕</button>
    </div>
  </div>`;

  const body=document.createElement('div');

  // Name + time fields
  const nameRow=document.createElement('div'); nameRow.className='gr g2'; nameRow.style.marginBottom='8px';
  const nameFg=document.createElement('div'); nameFg.className='fg'+(it.type!=='transport'?' full':'');
  nameFg.innerHTML=`<div class="fl">Name / Title</div>`;
  const nameInp=document.createElement('input'); nameInp.className='fi'; nameInp.value=it.name||'';
  nameInp.placeholder={hotel:'e.g. Hotel Excelsior',transport:'e.g. Private Transfer',meal:'e.g. Da Michele Restaurant',activity:'e.g. Colosseum Tour'}[it.type]||'Name';
  nameInp.dataset.ik='name';
  nameFg.appendChild(nameInp); nameRow.appendChild(nameFg);

  if(it.type!=='hotel'){
    const timeFg=document.createElement('div'); timeFg.className='fg';
    timeFg.innerHTML=`<div class="fl">Start Time</div>`;
    const tInp=document.createElement('input'); tInp.className='fi'; tInp.type='time'; tInp.value=it.time||''; tInp.dataset.ik='time';
    timeFg.appendChild(tInp); nameRow.appendChild(timeFg);
    const endFg=document.createElement('div'); endFg.className='fg';
    endFg.innerHTML=`<div class="fl">End Time</div>`;
    const eInp=document.createElement('input'); eInp.className='fi'; eInp.type='time'; eInp.value=it.endTime||''; eInp.dataset.ik='endTime';
    const durSpan=document.createElement('div'); durSpan.id='dur_'+it.id; durSpan.style.cssText='font-size:10px;color:var(--gold);margin-top:2px';
    durSpan.textContent=it.duration?'⏱ '+it.duration:'';
    endFg.appendChild(eInp); endFg.appendChild(durSpan); nameRow.appendChild(endFg);
  }
  body.appendChild(nameRow);

  // Desc row
  const descFg=document.createElement('div'); descFg.className='fg'; descFg.style.marginBottom='8px';
  descFg.innerHTML=`<div class="fl">Description / Notes</div>`;
  const descInp=document.createElement('input'); descInp.className='fi'; descInp.value=it.desc||''; descInp.placeholder='Details, confirmation number, dress code…'; descInp.dataset.ik='desc';
  descFg.appendChild(descInp); body.appendChild(descFg);

  // Type-specific extras
  if(it.type==='hotel'){
    const hotelExtra=document.createElement('div');
    hotelExtra.innerHTML=`<div class="gr g4" style="margin-bottom:8px">
      <div class="fg"><div class="fl">Stay (nights)</div><input class="fi" type="number" min="1" value="${it.hotelNights||1}" data-ik="hotelNights" data-num="1"></div>
      <div class="fg"><div class="fl">Check-In</div><input class="fi" type="time" value="${it.checkIn||'14:00'}" data-ik="checkIn"></div>
      <div class="fg"><div class="fl">Check-Out</div><input class="fi" type="time" value="${it.checkOut||'11:00'}" data-ik="checkOut"></div>
      <div class="fg"><div class="fl">Room Type</div><input class="fi" placeholder="Deluxe Sea View" value="${esc(it.roomType||'')}" data-ik="roomType"></div>
    </div>
    <div class="gr g2" style="margin-bottom:8px">
      <div class="fg">
        <div class="fl">Hotel Photo</div>
        <div class="img-zone${it.hotelImg?' has-img':''}" id="iz_h_${it.id}" data-iz-key="hotelImg" data-iz-item="${it.id}" data-iz-day="${dayIdx}">
          ${it.hotelImg
            ? `<img class="img-zone-preview" src="${esc(it.hotelImg)}" alt=""><div class="img-zone-overlay"><button class="iz-ovr-btn" data-iz-change>Change</button><button class="iz-ovr-btn" style="background:rgba(255,100,80,.9);color:#fff" data-iz-clear>Remove</button></div>`
            : `<div class="img-zone-empty"><span class="iz-icon">🖼️</span><span class="iz-label">Drop image here<br>or click to upload</span><span class="iz-sub">Also accepts URL below</span></div>`}
          <input type="file" accept="image/*" data-iz-file>
        </div>
        <div class="img-url-row">
          <input class="img-url-inp" placeholder="Or paste image URL…" value="${esc(it.hotelImg||'')}" data-iz-url>
          <button class="img-url-btn" data-iz-url-set>Set URL</button>
        </div>
      </div>
      <div class="fg"><div class="fl">Hotel Website</div><input class="fi" placeholder="https://hotel.com" value="${esc(it.link||'')}" data-ik="link"></div>
    </div>`;
    body.appendChild(hotelExtra);
  }

  if(it.type==='activity'){
    const catHtml=ACT_CATS.map(c=>`<span class="cat${it.cats&&it.cats.includes(c)?' sel':''}" data-cat="${c}">${c}</span>`).join('');
    const actExtra=document.createElement('div');
    actExtra.innerHTML=`<div style="margin-bottom:8px"><div class="fl" style="margin-bottom:4px">Category Tags</div><div class="cat-wrap">${catHtml}</div></div>
    <div class="gr g2" style="margin-bottom:8px">
      <div class="fg">
        <div class="fl">Photo</div>
        <div class="img-zone${it.img?' has-img':''}" id="iz_a_${it.id}" data-iz-key="img" data-iz-item="${it.id}" data-iz-day="${dayIdx}">
          ${it.img
            ? `<img class="img-zone-preview" src="${esc(it.img)}" alt=""><div class="img-zone-overlay"><button class="iz-ovr-btn" data-iz-change>Change</button><button class="iz-ovr-btn" style="background:rgba(255,100,80,.9);color:#fff" data-iz-clear>Remove</button></div>`
            : `<div class="img-zone-empty"><span class="iz-icon">🖼️</span><span class="iz-label">Drop image here<br>or click to upload</span><span class="iz-sub">Also accepts URL below</span></div>`}
          <input type="file" accept="image/*" data-iz-file>
        </div>
        <div class="img-url-row">
          <input class="img-url-inp" placeholder="Or paste image URL…" value="${esc(it.img||'')}" data-iz-url>
          <button class="img-url-btn" data-iz-url-set>Set URL</button>
        </div>
      </div>
      <div class="fg"><div class="fl">Booking / Info Link</div><input class="fi" placeholder="https://…" value="${esc(it.link||'')}" data-ik="link"></div>
    </div>`;
    body.appendChild(actExtra);
  }

  if(it.type==='transport'){
    const modeOpts=TRANSPORT_MODES.map(m=>`<option${m===(it.transportMode||'Car / Van')?' selected':''}>${m}</option>`).join('');
    const showImg=IMG_TRANSPORT.has(it.transportMode||'');
    const tExtra=document.createElement('div');
    tExtra.innerHTML=`<div class="gr g3" style="margin-bottom:8px">
      <div class="fg"><div class="fl">Mode</div><select class="fs" data-ik="transportMode">${modeOpts}</select></div>
      <div class="fg"><div class="fl">Origin</div><input class="fi" placeholder="e.g. Rome Termini" value="${esc(it.origin||'')}" data-ik="origin"></div>
      <div class="fg"><div class="fl">Destination</div><input class="fi" placeholder="e.g. Naples" value="${esc(it.dest||'')}" data-ik="dest"></div>
    </div>
    <div class="gr g2" style="margin-bottom:8px">
      ${showImg?`<div class="fg">
        <div class="fl">Photo</div>
        <div class="img-zone${it.img?' has-img':''}" id="iz_t_${it.id}" data-iz-key="img" data-iz-item="${it.id}" data-iz-day="${dayIdx}">
          ${it.img
            ? `<img class="img-zone-preview" src="${esc(it.img)}" alt=""><div class="img-zone-overlay"><button class="iz-ovr-btn" data-iz-change>Change</button><button class="iz-ovr-btn" style="background:rgba(255,100,80,.9);color:#fff" data-iz-clear>Remove</button></div>`
            : `<div class="img-zone-empty"><span class="iz-icon">🖼️</span><span class="iz-label">Drop image here<br>or click to upload</span><span class="iz-sub">Also accepts URL below</span></div>`}
          <input type="file" accept="image/*" data-iz-file>
        </div>
        <div class="img-url-row">
          <input class="img-url-inp" placeholder="Or paste image URL…" value="${esc(it.img||'')}" data-iz-url>
          <button class="img-url-btn" data-iz-url-set>Set URL</button>
        </div>
      </div>`:'<div></div>'}
      <div class="fg"><div class="fl">Website / Booking Link</div><input class="fi" placeholder="https://…" value="${esc(it.link||'')}" data-ik="link"></div>
    </div>`;
    body.appendChild(tExtra);
  }

  if(it.type==='meal'){
    const mtOpts=MEAL_TYPES.map(m=>`<option${m===it.mealType?' selected':''}>${m}</option>`).join('');
    const cuiOpts=CUISINE.map(c=>`<option${c===it.cuisine?' selected':''}>${c}</option>`).join('');
    const mExtra=document.createElement('div');
    mExtra.innerHTML=`<div class="gr g3" style="margin-bottom:8px">
      <div class="fg"><div class="fl">Meal Type</div><select class="fs" data-ik="mealType">${mtOpts}</select></div>
      <div class="fg"><div class="fl">Cuisine</div><select class="fs" data-ik="cuisine">${cuiOpts}</select></div>
      <div class="fg"><div class="fl">Reservation Time</div><input class="fi" type="time" value="${esc(it.resTime||'')}" data-ik="resTime"></div>
    </div>
    <div class="gr g2" style="margin-bottom:8px">
      <div class="fg"><div class="fl">Restaurant Name</div><input class="fi" placeholder="e.g. Da Michele" value="${esc(it.restaurant||'')}" data-ik="restaurant"></div>
      <div class="fg"><div class="fl">Booking Link</div><input class="fi" placeholder="https://…" value="${esc(it.link||'')}" data-ik="link"></div>
    </div>
    <div class="gr g2" style="margin-bottom:8px">
      <div class="fg">
        <div class="fl">Photo (optional)</div>
        <div class="img-zone${it.img?' has-img':''}" id="iz_m_${it.id}" data-iz-key="img" data-iz-item="${it.id}" data-iz-day="${dayIdx}">
          ${it.img
            ? `<img class="img-zone-preview" src="${esc(it.img)}" alt=""><div class="img-zone-overlay"><button class="iz-ovr-btn" data-iz-change>Change</button><button class="iz-ovr-btn" style="background:rgba(255,100,80,.9);color:#fff" data-iz-clear>Remove</button></div>`
            : `<div class="img-zone-empty"><span class="iz-icon">🖼️</span><span class="iz-label">Drop image here<br>or click to upload</span><span class="iz-sub">Also accepts URL below</span></div>`}
          <input type="file" accept="image/*" data-iz-file>
        </div>
        <div class="img-url-row">
          <input class="img-url-inp" placeholder="Or paste image URL…" value="${esc(it.img||'')}" data-iz-url>
          <button class="img-url-btn" data-iz-url-set>Set URL</button>
        </div>
      </div>
      <div></div>
    </div>`;
    body.appendChild(mExtra);
  }

  if(it.type==='misc'){
    const miscExtra=document.createElement('div');
    miscExtra.innerHTML=`<div class="gr g2" style="margin-bottom:8px">
      <div class="fg">
        <div class="fl">Photo (optional)</div>
        <div class="img-zone${it.img?' has-img':''}" id="iz_x_${it.id}" data-iz-key="img" data-iz-item="${it.id}" data-iz-day="${dayIdx}">
          ${it.img
            ? `<img class="img-zone-preview" src="${esc(it.img)}" alt=""><div class="img-zone-overlay"><button class="iz-ovr-btn" data-iz-change>Change</button><button class="iz-ovr-btn" style="background:rgba(255,100,80,.9);color:#fff" data-iz-clear>Remove</button></div>`
            : `<div class="img-zone-empty"><span class="iz-icon">🖼️</span><span class="iz-label">Drop image here<br>or click to upload</span><span class="iz-sub">Also accepts URL below</span></div>`}
          <input type="file" accept="image/*" data-iz-file>
        </div>
        <div class="img-url-row">
          <input class="img-url-inp" placeholder="Or paste image URL…" value="${esc(it.img||'')}" data-iz-url>
          <button class="img-url-btn" data-iz-url-set>Set URL</button>
        </div>
      </div>
      <div class="fg"><div class="fl">Link</div><input class="fi" placeholder="https://…" value="${esc(it.link||'')}" data-ik="link"></div>
    </div>`;
    body.appendChild(miscExtra);
  }

  // Price row
  const priceRow=document.createElement('div');
  priceRow.style.cssText='display:flex;align-items:center;gap:8px;padding-top:9px;border-top:1px solid var(--border);flex-wrap:wrap';
  priceRow.innerHTML=`<span style="font-size:12px;color:var(--soft)">Price:</span>
    <input class="fi" type="number" placeholder="0.00" step="0.01" min="0" value="${it.price||''}" style="width:90px" data-ik="price" data-num="1">
    <select class="fs" style="width:142px" data-ik="ipp">
      <option value="group"${it.ipp==='group'?' selected':''}>Entire group</option>
      <option value="person"${it.ipp==='person'?' selected':''}>Per person</option>
    </select>`;
  body.appendChild(priceRow);
  div.appendChild(body);
  return div;
}

// ═══════ ITEM FORM EVENT DELEGATION ═══════
// CRITICAL: This handler updates state ONLY. It does NOT rebuild any forms.
// Forms are only rebuilt on add/remove/dup.
$('focusForms')&&$('focusForms').addEventListener('input', e=>{
  const card=e.target.closest('[data-item-id]'); if(!card)return;
  const dayIdx=parseInt(card.dataset.dayIdx), id=card.dataset.itemId, ik=e.target.dataset.ik;
  if(!ik||isNaN(dayIdx))return;
  const it=S.days[dayIdx].items.find(i=>i.id===id); if(!it)return;

  // Update state directly — no form rebuild
  const isNum=!!e.target.dataset.num;
  const val=isNum?parseFloat(e.target.value)||0:e.target.value;
  it[ik]=val;

  // Handle special side-effects
  if(ik==='time'||ik==='endTime') recalcDuration(dayIdx,id);
  // img/hotelImg changes via drop zone handler, not direct input — nothing to do here

  // Debounce slow updates (timeline + sidebar + save)
  debounce('iupd_'+id,()=>{renderTimeline();updateCostSidebar();renderWeek();schedSave();},300);
});

$('focusForms')&&$('focusForms').addEventListener('change', e=>{
  // Handles select elements (transportMode, ipp, mealType etc.) + date/time native change events
  const card=e.target.closest('[data-item-id]'); if(!card)return;
  const dayIdx=parseInt(card.dataset.dayIdx), id=card.dataset.itemId, ik=e.target.dataset.ik;
  if(!ik||isNaN(dayIdx))return;
  const it=S.days[dayIdx].items.find(i=>i.id===id); if(!it)return;
  const val=e.target.dataset.num?parseFloat(e.target.value)||0:e.target.value;
  it[ik]=val;

  // Transport mode change requires rebuild (shows/hides image field)
  if(ik==='transportMode'){buildItemForms(dayIdx);renderTimeline();renderWeek();schedSave();return;}
  // Hotel nights requires span update + rebuild
  if(ik==='hotelNights'){applyHotelSpan(dayIdx,id);buildItemForms(dayIdx);renderTimeline();renderWeek();schedSave();return;}
  // Time fields: recalc duration
  if(ik==='time'||ik==='endTime') recalcDuration(dayIdx,id);

  debounce('iupd_'+id,()=>{renderTimeline();updateCostSidebar();renderWeek();schedSave();},300);
});

$('focusForms')&&$('focusForms').addEventListener('click', e=>{
  const card=e.target.closest('[data-item-id]'); if(!card)return;
  const dayIdx=parseInt(card.dataset.dayIdx), id=card.dataset.itemId;
  if(e.target.closest('[data-del]')){ removeItem(dayIdx,id); return; }
  if(e.target.closest('[data-dup]')){ dupItem(dayIdx,id); return; }
  if(e.target.closest('[data-lock]')){
    const it=S.days[dayIdx].items.find(i=>i.id===id); if(!it)return;
    it.locked=!it.locked;
    toast(it.locked?'🔒 Time locked — drag disabled':'🔓 Unlocked', it.locked?'warn':'success',1800);
    buildItemForms(dayIdx); renderTimeline(); schedSave(); return;
  }
  const catEl=e.target.closest('[data-cat]');
  if(catEl){
    const it=S.days[dayIdx].items.find(i=>i.id===id); if(!it)return;
    const cat=catEl.dataset.cat;
    if(it.cats.includes(cat))it.cats=it.cats.filter(c=>c!==cat); else it.cats.push(cat);
    catEl.classList.toggle('sel',it.cats.includes(cat));
    schedSave();
  }
});

// ═══════ TIMEZONE HELPER ═══════
function getDestTZ(){
  // Use arrival TZ of first outbound flight, or departure TZ if no arrival
  const ob=S.flights.find(f=>f.label==='Outbound'||f.id===0);
  if(ob&&ob.arrTZ) return ob.arrTZ;
  if(ob&&ob.depTZ) return ob.depTZ;
  // Fallback: any flight with a TZ set
  for(const f of S.flights){ if(f.arrTZ)return f.arrTZ; if(f.depTZ)return f.depTZ; }
  return Intl.DateTimeFormat().resolvedOptions().timeZone; // browser local
}

function getLocalTimeStr(tz){
  try{
    return new Intl.DateTimeFormat('en-US',{timeZone:tz,hour:'2-digit',minute:'2-digit',hour12:false}).format(new Date());
  }catch(e){return '';}
}

function updateTzBanner(){
  const tz=getDestTZ();
  const banner=$('tzBanner'),label=$('tzBannerLabel');
  if(!banner||!label)return;
  const short=tzShort(tz)||tz;
  label.textContent=tz.split('/').pop().replace(/_/g,' ')+' ('+short+')';
  banner.style.display='';
}

// ═══════ TIMELINE ═══════
function renderTimeline(){
  const d=S.days[S.currentDay]; if(!d||!Array.isArray(d.items))return;
  updateTzBanner();
  const conflicts=getConflicts(d.items),sorted=d.items.slice().sort(sortItems);
  const tot=dayTotal(S.currentDay);
  $('tlTitle').textContent='⏱ Day Schedule'+(tot>0?' — '+fmt(tot):'');
  const wrap=$('focusTl');
  if(!sorted.length){wrap.innerHTML='<div style="color:var(--soft);font-size:13px">No items scheduled yet.</div>';return;}
  const hotels=sorted.filter(it=>it.type==='hotel');
  const rest=sorted.filter(it=>it.type!=='hotel');
  wrap.innerHTML='';

  // Hotels — pinned, no drag
  hotels.forEach(it=>{
    const tstr=it.checkIn?'Check-in: '+it.checkIn:(it.checkOut?'Check-out: '+it.checkOut:'');
    const div=document.createElement('div'); div.className='tli'; div.dataset.itemId=it.id;
    div.innerHTML=`<div class="tld hotel"></div><div class="tlc">
      <div class="tltop"><div class="tlname">🏨 ${esc(it.name||'Hotel')}</div>${tstr?`<div class="tltime">${tstr}</div>`:''}</div>
      ${it.desc?`<div class="tldesc">${esc(it.desc)}</div>`:''}
      ${it.roomType?`<div class="tldesc">Room: ${esc(it.roomType)}</div>`:''}
      ${it.link?`<a href="${esc(it.link)}" target="_blank" style="font-size:11px;color:var(--blue);margin-top:2px;display:inline-block">🔗 Hotel website</a>`:''}
    </div>`;
    wrap.appendChild(div);
  });

  // Non-hotel items — with drag handles, gaps, lock indicators
  rest.forEach((it,idx)=>{
    // Free time gap
    if(idx>0){
      const prev=rest[idx-1];
      if(prev.endTime&&it.time){
        const gap=t2m(it.time)-t2m(prev.endTime);
        if(gap>5){
          const gh=Math.floor(gap/60),gm=gap%60;
          const g=document.createElement('div'); g.className='tlgap';
          g.innerHTML=`<div class="tlgap-l"></div>Free: ${gh>0?gh+'h ':''} ${gm>0?gm+'m':''}<div class="tlgap-l"></div>`;
          wrap.appendChild(g);
        }
      }
    }

    const isC=conflicts.has(it.id);
    const pax=parseInt(gv('numTravelers'))||1;
    const priceStr=it.price>0?fmt(it.ipp==='person'?(it.price||0)*pax:(it.price||0)):'';
    const transDesc=it.type==='transport'&&(it.origin||it.dest)?`${esc(it.origin||'?')} → ${esc(it.dest||'?')}`:'';
    const mealDesc=it.type==='meal'?[it.mealType,it.cuisine].filter(Boolean).join(' · '):'';
    const isAF=!!it._af;
    const canDrag=!isAF&&!it.locked;

    const tli=document.createElement('div');
    tli.className='tli';
    tli.dataset.itemId=it.id;
    tli.dataset.dayIdx=S.currentDay;
    if(canDrag){ tli.draggable=true; tli.dataset.draggable='1'; }

    tli.innerHTML=`<div class="tld ${it.type}"></div><div class="tlc${isC?' conflict':''}${it.locked?' locked':''}">
      <div class="tltop">
        <div class="tlname">${ICONS[it.type]||'•'} ${esc(it.name||'(unnamed)')}${isC?' <span class="cbadge">⚠</span>':''}${it.locked?' 🔒':''}</div>
        <div class="tl-row-actions">
          ${it.time?`<div class="tltime" id="tltime_${it.id}">${it.time}${it.endTime?' → '+it.endTime:''}</div>`:''}
          ${!isAF?`<span class="lock-btn${it.locked?' locked':''}" data-tl-lock="${it.id}" title="${it.locked?'Unlock':'Lock time'}">${it.locked?'🔒':'🔓'}</span>`:''}
          ${canDrag?`<span class="drag-handle" title="Drag to reorder or retime">⠿</span>`:''}
        </div>
      </div>
      ${it.duration?`<div class="tldur">⏱ ${it.duration}</div>`:''}
      ${transDesc?`<div class="tldesc">${transDesc}</div>`:''}
      ${mealDesc?`<div class="tldesc">${mealDesc}</div>`:''}
      ${it.desc?`<div class="tldesc">${esc(it.desc)}</div>`:''}
      ${priceStr?`<div class="tlprice">${priceStr}</div>`:''}
      ${it.link?`<a href="${esc(it.link)}" target="_blank" style="font-size:10px;color:var(--blue);margin-top:2px;display:inline-block">🔗 Link</a>`:''}
    </div>`;
    wrap.appendChild(tli);
  });

  // Wire up drag engine
  initTimelineDrag();
}

// ═══════ TIMELINE LOCK FROM TIMELINE CLICK ═══════
$('focusTl')&&$('focusTl').addEventListener('click',e=>{
  const lockEl=e.target.closest('[data-tl-lock]');
  if(!lockEl)return;
  const id=lockEl.dataset.tlLock;
  const dayIdx=S.currentDay;
  const it=S.days[dayIdx].items.find(i=>i.id===id); if(!it)return;
  it.locked=!it.locked;
  toast(it.locked?'🔒 Time locked':'🔓 Unlocked', it.locked?'warn':'success',1800);
  buildItemForms(dayIdx); renderTimeline(); schedSave();
});

// ═══════ DRAG ENGINE ═══════
// Supports: drag-to-reorder (drop between items) and drag-to-retime (vertical drag adjusts start time)
let dragState=null; // {id, dayIdx, startY, startMins, mode:'reorder'|'retime', origTime, origEndTime}
const ghost=$('retimeGhost')||{style:{},textContent:''};

function initTimelineDrag(){
  const wrap=$('focusTl');
  const draggables=wrap.querySelectorAll('[data-draggable="1"]');

  draggables.forEach(el=>{
    // Retime: pointer events on the drag handle ONLY
    const handle=el.querySelector('.drag-handle');
    if(handle) handle.addEventListener('pointerdown', onRetimeStart, {passive:false});
    // Reorder: HTML5 drag on the whole tli (not the handle)
    el.addEventListener('dragstart', onReorderStart);
  });

  wrap.querySelectorAll('.tli').forEach(el=>{
    el.addEventListener('dragover', onDragOver);
    el.addEventListener('dragleave', onDragLeave);
    el.addEventListener('drop', onDrop);
  });
  wrap.addEventListener('dragend', onDragEnd);
}

function onReorderStart(e){
  const tli=e.currentTarget;
  // Don't start reorder if clicking the handle (that's retime)
  if(e.target.closest('.drag-handle')){e.preventDefault();return;}
  const id=tli.dataset.itemId, dayIdx=parseInt(tli.dataset.dayIdx);
  const it=S.days[dayIdx]?.items.find(i=>i.id===id);
  if(!it||it.locked){e.preventDefault();return;}
  dragState={id, dayIdx, mode:'reorder', tli};
  tli.classList.add('dragging');
  e.dataTransfer.effectAllowed='move';
  e.dataTransfer.setData('text/plain',id);
}

function onRetimeStart(e){ /* retime via time inputs in form */ }


// ── REORDER (HTML5 drag/drop) ──
function onDragOver(e){
  if(!dragState||dragState.mode!=='reorder')return;
  e.preventDefault(); e.dataTransfer.dropEffect='move';
  const target=e.currentTarget;
  if(target.dataset.itemId===dragState.id)return;
  const rect=target.getBoundingClientRect();
  const mid=rect.top+rect.height/2;
  target.classList.remove('drag-over-top','drag-over-bottom');
  target.classList.add(e.clientY<mid?'drag-over-top':'drag-over-bottom');
}
function onDragLeave(e){
  e.currentTarget.classList.remove('drag-over-top','drag-over-bottom');
}
function onDrop(e){
  e.preventDefault();
  if(!dragState||dragState.mode!=='reorder')return;
  const target=e.currentTarget;
  target.classList.remove('drag-over-top','drag-over-bottom');
  const fromId=dragState.id, toId=target.dataset.itemId, dayIdx=dragState.dayIdx;
  if(fromId===toId)return;
  const items=S.days[dayIdx].items;
  const fromIdx=items.findIndex(i=>i.id===fromId);
  const toIdx=items.findIndex(i=>i.id===toId);
  if(fromIdx<0||toIdx<0)return;
  const rect=target.getBoundingClientRect();
  const insertBefore=e.clientY<rect.top+rect.height/2;
  const [moved]=items.splice(fromIdx,1);
  const newToIdx=items.findIndex(i=>i.id===toId);
  items.splice(insertBefore?newToIdx:newToIdx+1,0,moved);
  renderTimeline(); renderWeek(); schedSave();
  toast('Order updated','',1400);
}
function onDragEnd(e){
  if(dragState&&dragState.tli) dragState.tli.classList.remove('dragging');
  $('focusTl').querySelectorAll('.tli').forEach(el=>el.classList.remove('drag-over-top','drag-over-bottom'));
  dragState=null;
}

// ── RETIME (pointer drag — vertical movement → time shift) ──
// 1px = 1 minute. Snap to 5-minute increments.
function onRetimeMove(e){}
function onRetimeEnd(e){}

// ═══════ QUOTE ═══════
const CSYM={USD:'$',EUR:'€',GBP:'£',CAD:'CA$',AUD:'A$',JPY:'¥',MXN:'MX$',AED:'AED ',CHF:'CHF ',BRL:'R$',SGD:'S$',INR:'₹'};
function fmt(n){
  const r=parseFloat(gv('exchRate'))||1,c=gv('currency')||'USD',sym=CSYM[c]||'$',val=n*r;
  return sym+(c==='JPY'||c==='INR'?Math.round(val).toLocaleString():val.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g,','));
}

function buildQuote(){
  const pax=parseInt(gv('numTravelers'))||1,tName=gv('tripName')||'Itinerary',cName=gv('clientName')||'Client';
  let fTotal=0,iTotal=0;
  S.flights.forEach(f=>fTotal+=f.price||0);
  let html=`<div class="qsec"><div class="qhd"><span>📋 Overview</span></div>
    <div class="qrow"><span class="qk">Trip</span><span class="qv">${esc(tName)}</span></div>
    <div class="qrow"><span class="qk">Client</span><span class="qv">${esc(cName)}</span></div>
    <div class="qrow"><span class="qk">Travelers</span><span class="qv">${pax}</span></div>
    <div class="qrow"><span class="qk">Dates</span><span class="qv">${gv('tripStart')} → ${gv('tripEnd')}</span></div>
    <div class="qrow"><span class="qk">Duration</span><span class="qv">${gv('tripDur')}</span></div>
    <div class="qrow"><span class="qk">Destination(s)</span><span class="qv">${esc(gv('tripDest'))}</span></div>
  </div>`;
  if(S.flights.length){
    html+=`<div class="qsec"><div class="qhd"><span>✈️ Flights</span><span>${fmt(fTotal)}</span></div>`;
    S.flights.forEach(f=>{html+=`<div class="qrow"><span class="qk">${esc(f.label)}: ${esc(f.airline)} ${esc(f.num)} (${esc(f.cls)}) · ${esc(f.dep)} → ${esc(f.arr)}${f.duration?' · ⏱'+f.duration:''}</span><span class="qv">${fmt(f.price||0)}</span></div>`;});
    html+=`</div>`;
  }
  if(S.days.length){
    html+=`<div class="qsec"><div class="qhd"><span>🗓 Itinerary Costs</span></div>`;
    S.days.forEach((d,idx)=>{
      const items=d.items.filter(it=>!it._af&&!it._hs&&(it.price||0)>0);
      if(!items.length)return;
      const dtot=items.reduce((s,it)=>s+(it.ipp==='person'?(it.price||0)*pax:(it.price||0)),0);
      iTotal+=dtot;
      html+=`<div class="qrow" style="background:var(--warm);font-weight:600"><span class="qk" style="color:var(--ink)">Day ${idx+1} — ${d.date.toLocaleDateString('en-US',{weekday:'short',month:'short',day:'numeric'})}</span><span class="qv">${fmt(dtot)}</span></div>`;
      items.forEach(it=>{
        const tot=it.ipp==='person'?(it.price||0)*pax:(it.price||0);
        const od=it.origin&&it.dest?' '+esc(it.origin)+'→'+esc(it.dest):'';
        html+=`<div class="qrow"><span class="qk" style="padding-left:14px">${esc(it.name||'(unnamed)')}${od}${it.link?` <a href="${esc(it.link)}" target="_blank" style="color:var(--gold);font-size:10px">🔗</a>`:''}</span><span class="qv">${fmt(tot)}<span style="font-size:10px;color:var(--soft)"> ${it.ipp==='person'?'×'+pax+' pax':'group'}</span></span></div>`;
      });
    });
    html+=`</div>`;
  }
  const grand=fTotal+iTotal;
  html+=`<div class="qtotal"><div><div class="qtl">TOTAL TRIP COST</div><div style="font-size:11px;color:var(--soft);margin-top:1px">${fmt(grand/Math.max(pax,1))} per person</div></div><div class="qtv">${fmt(grand)}</div></div>`;
  html+=`<div class="qsec"><div class="qhd"><span>🧭 Prepared By</span></div><div class="qrow"><span class="qk">${esc(gv('agentName'))} — ${esc(gv('agencyName'))}</span><span class="qv">${esc(gv('agentEmail'))}</span></div></div>`;
  $('quoteOut').innerHTML=html;
}

// ═══════ PALETTE UTILITIES ═══════  // {itemId: {bg1,bg2,accent,css,avgLum}}
function luminance([r,g,b]){return 0.299*r+0.587*g+0.114*b;}
function avgRgb(arr){if(!arr||!arr.length)return[128,128,128];const s=arr.reduce((a,c)=>[a[0]+(c[0]||0),a[1]+(c[1]||0),a[2]+(c[2]||0)],[0,0,0]);return s.map(v=>Math.round(v/arr.length));}
function darken([r,g,b],f){return [Math.round(r*f),Math.round(g*f),Math.round(b*f)];}
function lighten([r,g,b],f){return [clamp(r+(255-r)*f),clamp(g+(255-g)*f),clamp(b+(255-b)*f)];}
function saturate([r,g,b],f){const g2=0.299*r+0.587*g+0.114*b;return [clamp(g2+(r-g2)*f),clamp(g2+(g-g2)*f),clamp(g2+(b-g2)*f)];}
function clamp(v){return Math.round(Math.max(0,Math.min(255,v)));}
function rgbStr([r,g,b]){return `rgb(${r},${g},${b})`;}
function rgbaStr([r,g,b],a){return `rgba(${r},${g},${b},${a})`;}
function hexStr([r,g,b]){return '#'+[r,g,b].map(v=>v.toString(16).padStart(2,'0')).join('');}

function extractPalette(src,itemId){
  // Palette extraction disabled (canvas cross-origin blocked in sandbox)
  // Use default theme colors
}

// Global trip palette: weighted average across all extracted palettes
function buildGlobalPalette(){
  // No palettes without canvas extraction - use defaults
  S.globalPalette=null;
}

function getDayPalette(dayIdx){
  try{
    if(!S.days[dayIdx])return S.globalPalette||null;
    for(const it of S.days[dayIdx].items){
      if(it&&it.id&&S.palettes[it.id])return S.palettes[it.id];
    }
  }catch(e){}
  return S.globalPalette||null;
}

// Get the first hotel item for a given day that is the START of a stay
function getHotelStart(dayIdx){
  if(!S.days[dayIdx]||!Array.isArray(S.days[dayIdx].items))return null;
  return S.days[dayIdx].items.find(it=>it&&it.type==='hotel'&&!it._af&&!it._hs)||null;
}

// ═══════ IMAGE DROP ZONE ENGINE ═══════
function applyImgToItem(zone,src){
  const id=zone.dataset.izItem,key=zone.dataset.izKey,dayIdx=parseInt(zone.dataset.izDay);
  const it=S.days[dayIdx]?.items.find(i=>i.id===id); if(!it)return;
  it[key]=src;
  if(src){
    zone.classList.add('has-img');
    zone.innerHTML=`<img class="img-zone-preview" src="${src.startsWith('data:')?src:esc(src)}" alt="">
      <div class="img-zone-overlay">
        <button class="iz-ovr-btn" data-iz-change>Change</button>
        <button class="iz-ovr-btn" style="background:rgba(255,100,80,.9);color:#fff" data-iz-clear>Remove</button>
      </div><input type="file" accept="image/*" data-iz-file>`;
    const urlInp=zone.closest('.fg')?.querySelector('[data-iz-url]');
    if(urlInp&&!src.startsWith('data:'))urlInp.value=src;
    toast('Photo added ✓','success',1600);
    extractPalette(src,id);
  }else{
    zone.classList.remove('has-img');
    zone.innerHTML=`<div class="img-zone-empty"><span class="iz-icon">🖼️</span><span class="iz-label">Drop image here<br>or click to upload</span><span class="iz-sub">Also accepts URL below</span></div><input type="file" accept="image/*" data-iz-file>`;
    const urlInp=zone.closest('.fg')?.querySelector('[data-iz-url]');
    if(urlInp)urlInp.value='';
    delete S.palettes[id];
  }
  debounce('iupd_'+id,()=>{renderTimeline();renderWeek();schedSave();},300);
}

// Delegated listeners on focusForms
(function(){
  const ff=$('focusForms');
  if(!ff)return;
  ff.addEventListener('click',e=>{
    const zone=e.target.closest('.img-zone'); if(!zone)return;
    if(e.target.closest('[data-iz-change]')){zone.querySelector('[data-iz-file]')?.click();return;}
    if(e.target.closest('[data-iz-clear]')){applyImgToItem(zone,'');return;}
    if(e.target.closest('[data-iz-url-set]')){
      const ui=zone.closest('.fg')?.querySelector('[data-iz-url]');
      if(ui)applyImgToItem(zone,ui.value.trim());return;
    }
    if(!e.target.closest('button'))zone.querySelector('[data-iz-file]')?.click();
  },true);
  ff.addEventListener('keydown',e=>{
    if(e.key!=='Enter')return;
    const ui=e.target.closest('[data-iz-url]'); if(!ui)return;
    e.preventDefault();
    const zone=ui.closest('.fg')?.querySelector('.img-zone');
    if(zone)applyImgToItem(zone,ui.value.trim());
  });
  ff.addEventListener('change',e=>{
    const fi=e.target.closest('[data-iz-file]'); if(!fi)return;
    const file=fi.files[0]; if(!file||!file.type.startsWith('image/'))return;
    const r=new FileReader();
    r.onload=ev=>applyImgToItem(fi.closest('.img-zone'),ev.target.result);
    r.readAsDataURL(file); fi.value='';
  });
  ff.addEventListener('dragover',e=>{
    const z=e.target.closest('.img-zone'); if(!z)return;
    e.preventDefault();e.stopPropagation();e.dataTransfer.dropEffect='copy';z.classList.add('drag-over');
  });
  ff.addEventListener('dragleave',e=>{const z=e.target.closest('.img-zone');if(z)z.classList.remove('drag-over');});
  ff.addEventListener('drop',e=>{
    const z=e.target.closest('.img-zone'); if(!z)return;
    e.preventDefault();e.stopPropagation();z.classList.remove('drag-over');
    const file=e.dataTransfer.files[0];
    if(file&&file.type.startsWith('image/')){const r=new FileReader();r.onload=ev=>applyImgToItem(z,ev.target.result);r.readAsDataURL(file);return;}
    const url=e.dataTransfer.getData('text/uri-list')||e.dataTransfer.getData('text/plain');
    if(url&&(url.startsWith('http')||url.startsWith('data:')))applyImgToItem(z,url);
  });
})();

document.addEventListener('paste',e=>{
  const zone=document.activeElement?.closest('.img-zone')||document.activeElement?.closest('.fg')?.querySelector('.img-zone');
  if(!zone)return;
  const items=e.clipboardData?.items; if(!items)return;
  for(const item of items){
    if(item.type.startsWith('image/')){
      const r=new FileReader();
      r.onload=ev=>applyImgToItem(zone,ev.target.result);
      r.readAsDataURL(item.getAsFile());
      e.preventDefault();return;
    }
  }
});

// ═══════ SLIDESHOW ═══════
let ssIdx=0;
function launchSS(){
  buildQuote();
  const slides=[],tName=gv('tripName')||'Your Trip',cName=gv('clientName')||'',pax=parseInt(gv('numTravelers'))||1;
  const w=tName.split(' '),w1=w[0]||tName,wrest=w.slice(1).join(' ');
  // Use global palette if any images exist, else defaults
  const GP=S.globalPalette;
  const D_BG='linear-gradient(135deg,#1A2840,#2C3E5E 60%,#1A3550)';
  const D_DAY='#0D1A2E';
  const D_SUM='linear-gradient(135deg,#1A2840,#07101E)';
  const D_ACC='var(--goldb)';
  const D_TXT='#FFFFFF';
  const D_SUB='rgba(255,255,255,.5)';
  const titBg=GP?GP.css:D_BG;
  const titTxt=GP?GP.textMain:D_TXT;
  const titSub=GP?GP.textSub:D_SUB;
  const titAcc=GP?GP.accent:D_ACC;

  // ── TITLE SLIDE ──
  slides.push(`<div class="ssslide title on" style="background:${titBg}">
    <div class="ss-tn" style="color:${titTxt}"><em style="color:${titAcc}">${esc(w1)}</em>${wrest?' '+esc(wrest):''}</div>
    <div class="ss-dates" style="color:${titSub}">${gv('tripStart')} → ${gv('tripEnd')} · ${gv('tripDur')}</div>
    ${cName?`<div class="ss-client" style="color:${titSub}">Prepared for ${esc(cName)} · ${pax} traveller${pax>1?'s':''}</div>`:''}
    <div class="ss-orn" style="color:${titTxt}">✦</div>
  </div>`);

  // ── FLIGHTS SLIDE ──
  if(S.flights.length){
    const dayBg=GP?GP.css:D_DAY;
    const ac=GP?GP.accent:D_ACC;
    const txt=GP?GP.textMain:D_TXT;
    const sub=GP?GP.textSub:D_SUB;
    const fi=S.flights.map(f=>`<div class="ss-item">
      <div>
        <div class="ss-itype" style="color:${ac}">✈ ${esc(f.label)}</div>
        <div class="ss-iname" style="color:${txt}">${esc(f.airline)} ${esc(f.num)} — ${esc(f.cls)}</div>
        <div class="ss-idesc" style="color:${sub}">${esc(f.dep)} → ${esc(f.arr)}${f.duration?' · ⏱'+f.duration:''}</div>
      </div>
    </div>`).join('');
    slides.push(`<div class="ssslide dayside" style="background:${dayBg}">
      <div class="ss-dh" style="color:${ac}">Flights</div>
      <div class="ss-dt" style="color:${txt}">Flight Schedule</div>
      <div class="ss-items-grid">${fi}</div>
    </div>`);
  }

  // Track which hotels have had their intro slide shown
  const hotelIntroShown=new Set();

  // ── DAY SLIDES ──
  S.days.forEach((d,idx)=>{
    const editable=d.items.filter(it=>!it._hs);
    if(!editable.length)return;
    const ds=d.date.toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric'});
    const dayPal=getDayPalette(idx);
    const dayBg=dayPal?dayPal.css:(GP?GP.css:D_DAY);
    const ac=dayPal?dayPal.accent:(GP?GP.accent:D_ACC);
    const txt=dayPal?dayPal.textMain:(GP?GP.textMain:D_TXT);
    const sub=dayPal?dayPal.textSub:(GP?GP.textSub:D_SUB);

    // ── HOTEL INTRO SLIDE at beginning of stay ──
    const hotelStart=getHotelStart(idx);
    if(hotelStart&&!hotelIntroShown.has(hotelStart.id)){
      hotelIntroShown.add(hotelStart.id);
      const hImg=hotelStart.hotelImg||hotelStart.img||'';
      const hPal=S.palettes[hotelStart.id]||dayPal||null;
      const hBg=hPal?hPal.css:(GP?GP.css:D_DAY);
      const hAc=hPal?hPal.accent:(GP?GP.accent:D_ACC);
      const hTxt=hPal?hPal.textMain:(GP?GP.textMain:D_TXT);
      const hSub=hPal?hPal.textSub:(GP?GP.textSub:D_SUB);
      if(hImg){
        // Full-bleed hotel image slide
        const capGrad=hPal?hPal.capGrad||(GP?GP.capGrad:'linear-gradient(transparent,rgba(0,0,0,.8))'):'linear-gradient(transparent,rgba(0,0,0,.8))';
        slides.push(`<div class="ssslide imgslide">
          <img class="ss-imgfull" src="${hImg.startsWith('data:')?hImg:esc(hImg)}" alt="" onerror="this.parentNode.style.display='none'">
          <div class="ss-imgcap" style="background:${capGrad}">
            <div class="ss-hotel-label" style="color:${hAc}">🏨 Your Stay</div>
            <div class="ss-ict">${esc(hotelStart.name||'Hotel')}</div>
            <div class="ss-ics">${hotelStart.checkIn?'Check-in '+hotelStart.checkIn:''} · ${(hotelStart.hotelNights||1)} night${(hotelStart.hotelNights||1)>1?'s':''}</div>
            ${hotelStart.roomType?`<div class="ss-ics">${esc(hotelStart.roomType)}</div>`:''}
          </div>
        </div>`);
      } else {
        // No image — card-style hotel intro
        slides.push(`<div class="ssslide dayside" style="background:${hBg}">
          <div class="ss-dh" style="color:${hAc}">🏨 Your Stay</div>
          <div class="ss-dt" style="color:${hTxt}">${esc(hotelStart.name||'Hotel')}</div>
          <div style="color:${hSub};font-size:14px;margin-top:8px">
            ${hotelStart.checkIn?'Check-in: '+hotelStart.checkIn:''}&nbsp;
            ${hotelStart.checkOut?'Check-out: '+hotelStart.checkOut:''}
          </div>
          <div style="color:${hSub};font-size:13px;margin-top:4px">${(hotelStart.hotelNights||1)} night${(hotelStart.hotelNights||1)>1?'s':''}${hotelStart.roomType?' · '+esc(hotelStart.roomType):''}</div>
        </div>`);
      }
    }

    // ── FULL-BLEED IMAGE SLIDES for activities/transport with images ──
    editable.filter(it=>
      (it.img||it.hotelImg)&&
      (it.type==='activity'||it.type==='meal'||it.type==='misc'||IMG_TRANSPORT.has(it.transportMode||''))&&
      it.type!=='hotel'
    ).forEach(it=>{
      const img=it.img||it.hotelImg||'';
      const pal=S.palettes[it.id]||dayPal||null;
      const capGrad=pal?pal.capGrad||(GP?GP.capGrad:'linear-gradient(transparent,rgba(0,0,0,.8))'):'linear-gradient(transparent,rgba(0,0,0,.8))';
      const capAc=pal?pal.accent:(GP?GP.accent:D_ACC);
      slides.push(`<div class="ssslide imgslide">
        <img class="ss-imgfull" src="${img.startsWith('data:')?img:esc(img)}" alt="" onerror="this.parentNode.style.display='none'">
        <div class="ss-imgcap" style="background:${capGrad}">
          <div class="ss-hotel-label" style="color:${capAc}">${ICONS[it.type]||'•'} ${it.type}</div>
          <div class="ss-ict">${esc(it.name)}</div>
          <div class="ss-ics">Day ${idx+1} · ${ds}</div>
        </div>
      </div>`);
    });

    // ── DAY SCHEDULE SLIDE ──
    const sorted=editable.slice().sort(sortItems);
    const iHtml=sorted.map(it=>{
      const img=it.img||it.hotelImg||'';
      const ts=it.type==='hotel'?(it.checkIn?'Check-in: '+it.checkIn:''):(it.time?it.time+(it.endTime?' → '+it.endTime+(it.duration?' · ⏱'+it.duration:''):''):'');
      const ps=it.price>0?fmt(it.ipp==='person'?(it.price||0)*pax:(it.price||0)):'';
      const md=it.type==='meal'?[it.mealType,it.cuisine].filter(Boolean).join(' · '):'';
      return `<div class="ss-item">
        ${img?`<img class="ss-iimg" src="${img.startsWith('data:')?img:esc(img)}" alt="" >`:''}
        <div>
          <div class="ss-itype" style="color:${ac}">${ICONS[it.type]||'•'} ${it.type}</div>
          <div class="ss-iname" style="color:${txt}">${esc(it.name||'(unnamed)')}</div>
          ${ts?`<div class="ss-itime" style="color:${sub}">${ts}</div>`:''}
          ${md?`<div class="ss-idesc" style="color:${sub}">${md}</div>`:''}
          ${it.desc?`<div class="ss-idesc" style="color:${sub}">${esc(it.desc)}</div>`:''}
          ${ps?`<div style="font-size:11px;color:${ac};margin-top:1px">${ps}</div>`:''}
        </div>
      </div>`;
    }).join('');
    slides.push(`<div class="ssslide dayside" style="background:${dayBg}">
      <div class="ss-dh" style="color:${ac}">Day ${idx+1}</div>
      <div class="ss-dt" style="color:${txt}">${ds}</div>
      <div class="ss-items-grid">${iHtml}</div>
    </div>`);
  });

  // ── SUMMARY SLIDE ──
  const gtEl=document.querySelector('.qtv'),ppEl=document.querySelector('.qtotal div div:last-child');
  const sumBg=GP?`linear-gradient(135deg,${GP.bg1},${GP.bg2})`:D_SUM;
  const sumAc=GP?GP.accent:D_ACC;
  const sumTxt=GP?GP.textMain:D_TXT;
  const sumSub=GP?GP.textSub:D_SUB;
  slides.push(`<div class="ssslide sumslide" style="background:${sumBg}">
    <div style="font-size:10px;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:${sumAc};margin-bottom:12px">Your Investment</div>
    <div class="ss-stitle" style="color:${sumTxt}">Complete Trip Package</div>
    <div class="ss-stotal" style="color:${sumAc}">${gtEl?gtEl.textContent:'—'}</div>
    <div style="font-size:13px;color:${sumSub};margin-top:5px">${ppEl?ppEl.textContent:''}</div>
    <div style="margin-top:22px;font-size:11px;color:${sumSub}">${esc(gv('agentName'))} · ${esc(gv('agencyName'))}</div>
    <div class="ss-orn" style="color:${sumTxt}">✦</div>
  </div>`);

  $('ssslides').innerHTML=slides.join('');
  ssIdx=0; showSlide(0);
  $('sslay').classList.add('open');
  $('sstrip').textContent=tName;
}
function showSlide(n){const all=document.querySelectorAll('.ssslides .ssslide');all.forEach((s,i)=>s.classList.toggle('on',i===n));$('sscnt').textContent=(n+1)+'/'+all.length;}
function ssMove(d){const all=document.querySelectorAll('.ssslides .ssslide');ssIdx=Math.max(0,Math.min(all.length-1,ssIdx+d));showSlide(ssIdx);}

// ═══════ PDF ITINERARY SUMMARY ═══════
function printItinerary(){
  buildQuote();
  // Build a printable div and use window.print()
  let overlay=document.getElementById('itinPrintOverlay');
  if(!overlay){
    overlay=document.createElement('div');
    overlay.id='itinPrintOverlay';
    document.body.appendChild(overlay);
  }
  const pax=parseInt(gv('numTravelers'))||1;
  const acc=S.globalPalette?S.globalPalette.accent:'#B07838';
  let h='<div style="font-family:sans-serif;max-width:760px;margin:0 auto;padding:32px 36px;color:#16140D">';
  // Header
  h+='<div style="border-bottom:3px solid '+acc+';padding-bottom:16px;margin-bottom:20px;display:flex;justify-content:space-between;align-items:flex-start">';
  h+='<div><div style="font-size:26px;font-weight:700;letter-spacing:.04em">Atlas</div>';
  h+='<div style="font-size:10px;color:'+acc+';letter-spacing:.14em;text-transform:uppercase;margin-top:3px">Client Itinerary Summary</div></div>';
  h+='<div style="text-align:right"><div style="font-size:15px;font-weight:700">'+esc(gv('clientName')||'Client')+'</div>';
  h+='<div style="font-size:13px;color:#58544C">'+esc(gv('tripName')||'')+'</div>';
  h+='<div style="font-size:11px;color:#9B968E">'+gv('tripStart')+' → '+gv('tripEnd')+' · '+gv('tripDur')+'<br>';
  h+=pax+' traveller'+(pax>1?'s':'')+' · '+esc(gv('tripDest'))+'</div></div></div>';
  // Flights
  if(S.flights.length){
    h+='<div style="background:'+acc+';color:#fff;padding:6px 12px;font-size:10px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;margin-bottom:0">✈ Flights</div>';
    h+='<table style="width:100%;border-collapse:collapse;margin-bottom:14px;border:1px solid #E0DBD3">';
    S.flights.forEach(f=>{
      h+='<tr style="border-bottom:1px solid #E0DBD3"><td style="padding:7px 10px;font-size:11px">'+esc(f.label)+': <b>'+esc(f.airline)+' '+esc(f.num)+'</b> ('+esc(f.cls)+')</td>';
      h+='<td style="padding:7px 10px;font-size:11px">'+esc(f.dep)+' → '+esc(f.arr)+(f.duration?' · ⏱'+f.duration:'')+'</td></tr>';
    });
    h+='</table>';
  }
  // Days
  S.days.forEach((d,idx)=>{
    const items=d.items.filter(it=>!it._af&&!it._hs);
    if(!items.length)return;
    const ds=d.date.toLocaleDateString('en-US',{weekday:'short',month:'short',day:'numeric'});
    const dtot=dayTotal(idx);
    h+='<div style="border:1px solid #E0DBD3;border-radius:8px;margin-bottom:12px;overflow:hidden">';
    h+='<div style="background:#EDE8DF;padding:8px 14px;display:flex;justify-content:space-between">';
    h+='<b>Day '+(idx+1)+' — '+ds+'</b>';
    if(dtot>0)h+='<span style="color:#3A6B4A;font-weight:600">'+fmt(dtot)+'</span>';
    h+='</div>';
    items.slice().sort(sortItems).forEach(it=>{
      const ICONS2={hotel:'🏨',activity:'🎯',transport:'🚗',misc:'📌',meal:'🍽️',flight:'✈'};
      const ts=it.type==='hotel'?(it.checkIn?'Check-in '+it.checkIn:''):(it.time?it.time+(it.endTime?' → '+it.endTime:''):'');
      const pr=it.price>0?fmt(it.ipp==='person'?(it.price||0)*pax:(it.price||0)):'';
      h+='<div style="display:flex;gap:10px;padding:8px 14px;border-top:1px solid #E0DBD3;align-items:flex-start">';
      if(it.img||it.hotelImg){
        const imgSrc=it.hotelImg||it.img;
        h+='<img src="'+( imgSrc.startsWith('data:')?imgSrc:esc(imgSrc) )+'" style="width:52px;height:40px;border-radius:5px;object-fit:cover;flex-shrink:0" >';
      } else {
        h+='<div style="width:52px;height:40px;border-radius:5px;background:#EDE8DF;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:16px">'+(ICONS2[it.type]||'•')+'</div>';
      }
      h+='<div><div style="font-size:9px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:'+acc+'">'+(it.type||'')+'</div>';
      h+='<div style="font-size:12px;font-weight:600">'+esc(it.name||'(unnamed)')+'</div>';
      if(ts)h+='<div style="font-size:10px;color:#2D5FA0">'+ts+'</div>';
      if(it.desc)h+='<div style="font-size:10px;color:#9B968E">'+esc(it.desc)+'</div>';
      if(pr)h+='<div style="font-size:10px;font-weight:600;color:#3A6B4A">'+pr+'</div>';
      h+='</div></div>';
    });
    h+='</div>';
  });
  // Totals
  const fT=S.flights.reduce((s,f)=>s+(f.price||0),0);
  let iT=0; S.days.forEach((_,i)=>iT+=dayTotal(i));
  const grand=fT+iT;
  h+='<div style="background:#FBF5EA;border:2px solid #D4A254;border-radius:8px;padding:14px 16px;display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">';
  h+='<div><div style="font-size:12px;font-weight:600;color:#B07838">TOTAL TRIP COST</div>';
  h+='<div style="font-size:11px;color:#9B968E">'+fmt(grand/Math.max(pax,1))+' per person</div></div>';
  h+='<div style="font-size:28px;font-weight:700;color:#B07838">'+fmt(grand)+'</div></div>';
  if(gv('clientNotes'))h+='<div style="background:#F5F2ED;border-radius:8px;padding:12px 14px;margin-bottom:12px"><div style="font-size:10px;font-weight:600;color:#9B968E;text-transform:uppercase;letter-spacing:.1em;margin-bottom:4px">Client Notes</div><div style="font-size:11px;color:#58544C">'+esc(gv('clientNotes'))+'</div></div>';
  h+='<div style="border-top:1px solid #E0DBD3;padding-top:12px;display:flex;justify-content:space-between;font-size:10px;color:#9B968E">';
  h+='<span>'+esc(gv('agentName'))+(gv('agencyName')?' · '+esc(gv('agencyName')):'')+(gv('agentEmail')?' · '+esc(gv('agentEmail')):'')+'</span>';
  h+='<span>'+new Date().toLocaleDateString('en-US',{year:'numeric',month:'long',day:'numeric'})+'</span></div>';
  h+='</div>';

  const _cb=document.createElement('div');
  _cb.style.cssText='position:sticky;top:0;background:#1A2840;color:#fff;padding:10px 20px;display:flex;align-items:center;justify-content:space-between;z-index:10;font-size:13px';
  _cb.innerHTML='<span>📋 Itinerary — use browser Print (Ctrl+P / Cmd+P) to save PDF</span>';
  const _xb=document.createElement('button');
  _xb.textContent='✕ Close';
  _xb.style.cssText='background:rgba(255,255,255,.15);color:#fff;border:none;border-radius:7px;padding:6px 14px;cursor:pointer;font-size:12px;margin-left:12px';
  _xb.onclick=function(){const ov=document.getElementById('itinPrintOverlay');if(ov)ov.style.display='none';};
  _cb.appendChild(_xb);
  overlay.innerHTML=h;
  overlay.insertBefore(_cb,overlay.firstChild);
  overlay.style.cssText='position:fixed;inset:0;z-index:2000;background:#fff;overflow:auto;display:block';
}

// ═══════ AUTOSAVE ═══════
let saveTimer;
function schedSave(){clearTimeout(saveTimer);saveTimer=setTimeout(doSave,4000);}
// State is held in-memory in S — no localStorage needed
// Export/import via JSON for session persistence
function doSave(){
  try{
    // Pulse the dot to show state is current
    const dot=$('asDot');if(dot){dot.classList.add('saved');setTimeout(()=>dot.classList.remove('saved'),1400);}
  }catch(e){}
}
function doLoad(){
  // No localStorage in this environment - state lives in S
  return false;
}
// Export/import disabled (Blob download blocked in sandbox)
function exportState(){toast('Use the PDF export buttons to save your work.','warn',3000);}
function importState(file){}
function importState(file){
  if(!file)return;
  const r=new FileReader();
  r.onload=ev=>{
    try{
      const data=JSON.parse(ev.target.result);
      S.flights=data.f||[]; S.fSeq=data.fs||0; S.iSeq=data.is||0;
      S.days=(data.d||[]).map(d=>({...d,date:new Date(d.date)}));
      if(data.fields)Object.entries(data.fields).forEach(([k,v])=>{const e=$(k);if(e)e.value=v||'';});
      syncDates(); renderFlights(); toast('Itinerary imported!','success'); go(1);
    }catch(e){toast('Import failed — invalid file','error');}
  };
  r.readAsText(file);
}

// ═══════ KEYBOARD SHORTCUTS ═══════
document.addEventListener('keydown',e=>{
  if(!$('sslay').classList.contains('open')){
    if(e.key==='ArrowRight'&&$('sslay').classList.contains('open'))ssMove(1);
    if(S.currentStage!==4||!S.focusOpen)return;
    if(e.target.tagName==='INPUT'||e.target.tagName==='TEXTAREA'||e.target.tagName==='SELECT')return;
    if(e.key==='ArrowLeft')navDay(-1);
    else if(e.key==='ArrowRight')navDay(1);
    else if(e.key==='Escape')closeFocus();
    else if(e.key.toLowerCase()==='n')addItem(S.currentDay,'activity');
    else if(e.key.toLowerCase()==='h')addItem(S.currentDay,'hotel');
    else if(e.key.toLowerCase()==='t')addItem(S.currentDay,'transport');
    else if(e.key.toLowerCase()==='m')addItem(S.currentDay,'meal');
  } else {
    if(e.key==='ArrowRight'||e.key==='ArrowDown')ssMove(1);
    else if(e.key==='ArrowLeft'||e.key==='ArrowUp')ssMove(-1);
    else if(e.key==='Escape')$('sslay').classList.remove('open');
  }
});

function navDay(d){focusDay(Math.max(0,Math.min(S.days.length-1,S.currentDay+d)));}

// ═══════ WIRE UP BUTTONS ═══════
$('btnStart').onclick=()=>go(1);
$('btnExport').onclick=()=>exportState();
$('s1back').onclick=()=>go(0);$('s1next').onclick=()=>go(2);
$('s2back').onclick=()=>go(1);$('s2next').onclick=()=>go(3);
$('s3back').onclick=()=>go(2);$('s3next').onclick=()=>go(4);
$('s4back').onclick=()=>go(3);$('s4next').onclick=()=>{buildQuote();go(5);};
$('s5back').onclick=()=>go(4);
$('addFlightBtn').onclick=()=>{addFlight('Connecting');schedSave();};
$('addHotelBtn').onclick=()=>addItem(S.currentDay,'hotel');
$('addActivityBtn').onclick=()=>addItem(S.currentDay,'activity');
$('addTransportBtn').onclick=()=>addItem(S.currentDay,'transport');
$('addMiscBtn').onclick=()=>addItem(S.currentDay,'misc');
$('addMealBtn').onclick=()=>addItem(S.currentDay,'meal');
$('prevDayBtn').onclick=()=>navDay(-1);
$('nextDayBtn').onclick=()=>navDay(1);
$('closeFocusBtn').onclick=()=>closeFocus();
$('btnPrintQuote').onclick=()=>{buildQuote();setTimeout(()=>{try{window.print();}catch(e){toast('Use browser Print (Ctrl+P / Cmd+P)','warn',3000);}},200);};
$('btnPrintItin').onclick=()=>printItinerary();
$('btnSlideshow').onclick=()=>launchSS();
$('ssPrev').onclick=()=>ssMove(-1);
$('ssNext').onclick=()=>ssMove(1);
$('ssClose').onclick=()=>$('sslay').classList.remove('open');
document.querySelectorAll('.ts').forEach(t=>t.addEventListener('click',()=>{const n=parseInt(t.dataset.stage);if(n<=S.currentStage+1)go(n);}));
$('tripStart').addEventListener('change',syncDates);
$('tripEnd').addEventListener('change',syncDates);
$('currency').addEventListener('change',()=>{if(S.currentStage===5)buildQuote();});
$('exchRate').addEventListener('input',()=>debounce('quote',()=>{if(S.currentStage===5)buildQuote();},400));
document.querySelectorAll('#s1 .fi,#s1 .ft,#s2 .fi,#s2 .ft,#s2 .fs,#s3 .fi').forEach(el=>el.addEventListener('input',()=>debounce('fields',doSave,2500)));

// ═══════ INIT ═══════
addFlight('Outbound');
addFlight('Return');
</script>

</body>
</html>
