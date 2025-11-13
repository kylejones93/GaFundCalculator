<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Georgia Fund — Asset Pro Forma Calculator</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
  <style>
    :root{font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;margin:0;padding:0;color:#0f172a}
    body{background:#f8fafc;padding:28px}
    .card{background:#fff;border-radius:12px;box-shadow:0 6px 24px rgba(2,6,23,0.08);padding:20px;max-width:960px;margin:12px auto;position:relative}
    .logo{position:absolute;top:20px;right:20px;width:120px}
    h1{font-size:20px;margin:0 0 8px}
    p.lead{color:#475569;margin:0 0 18px}
    .grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    label{display:block;font-size:12px;color:#475569;margin-bottom:6px}
    input[type="text"], input[type="number"]{width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef6;font-size:14px}
    .yellow{background:linear-gradient(180deg,#fff9d6,#fff6c2);border:1px solid #f0e38a}
    .output{background:#0f172a;color:#fff;padding:12px;border-radius:8px}
    .row{display:flex;gap:8px;align-items:center}
    .col{flex:1}
    .big{font-size:18px;font-weight:600}
    .muted{color:#64748b;font-size:13px}
    .full{grid-column:1 / -1}
    .note{font-size:12px;color:#94a3b8}
    .actions{display:flex;gap:8px;justify-content:flex-end;margin-top:12px}
    button{padding:10px 14px;border-radius:10px;border:0;background:#0ea5a4;color:#fff;font-weight:600;cursor:pointer}
    button.secondary{background:#64748b}
    #downloadPdf{background:#2563eb}
    @media(max-width:720px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="card" id="calculator">
    <img src="Logo-vertical-green-NT.png" alt="Roots Logo" class="logo" />
    <h1>Georgia Fund — Asset Pro Forma Calculator</h1>
    <p class="lead">Editable (yellow) fields — change values and the pro forma updates instantly.</p>

    <div class="grid">
      <div>
        <label>Property Address</label>
        <input class="yellow" id="address" type="text" value="123 Main" />
      </div>
      <div>
        <label>City / Market</label>
        <input class="yellow" id="city" type="text" value="Atlanta" />
      </div>
      <div>
        <label>Seed Purchase Price (Seed PP)</label>
        <input class="yellow" id="seedPP" type="number" step="1" value="170000" />
      </div>
      <div>
        <label>Roots REIT Purchase Price (optional)</label>
        <input id="reitPP" type="number" step="1" value="155000" />
      </div>
      <div>
        <label>Renovations / Initial Vacancy</label>
        <input class="yellow" id="renovations" type="number" step="1" value="25000" />
      </div>
      <div>
        <label>Closing Costs and Fees</label>
        <input class="yellow" id="closingCosts" type="number" step="1" value="4000" />
      </div>
      <div>
        <label>Monthly Rent</label>
        <input class="yellow" id="monthlyRent" type="number" step="0.01" value="1746" />
      </div>
      <div>
        <label>% Vacancy Loss</label>
        <input class="yellow" id="vacancyPct" type="number" step="0.001" value="0.06" />
      </div>
      <div>
        <label>% Bad Debt</label>
        <input class="yellow" id="badDebtPct" type="number" step="0.001" value="0.04" />
      </div>
      <div>
        <label>Property Mgmt. (% of revenue)</label>
        <input class="yellow" id="propMgmtPct" type="number" step="0.0001" value="0.0542" />
      </div>
      <div>
        <label>Tax (annual)</label>
        <input class="yellow" id="tax" type="number" step="1" value="1825" />
      </div>
      <div>
        <label>Insurance (annual)</label>
        <input class="yellow" id="insurance" type="number" step="1" value="-1150" />
      </div>
      <div>
        <label>Turnover (annual)</label>
        <input class="yellow" id="turnover" type="number" step="1" value="-1775" />
      </div>
      <div>
        <label>Maintenance (annual)</label>
        <input class="yellow" id="maintenance" type="number" step="1" value="-750" />
      </div>
      <div>
        <label>Landscaping (annual)</label>
        <input class="yellow" id="landscaping" type="number" step="1" value="-800" />
      </div>
      <div>
        <label>Other (annual)</label>
        <input class="yellow" id="otherExp" type="number" step="1" value="-150" />
      </div>
      <div>
        <label>Cap Rate (for FMV)</label>
        <input class="yellow" id="capRate" type="number" step="0.0001" value="0.07523999855" />
      </div>
      <div class="full">
        <label>Notes / Memo</label>
        <input id="memo" type="text" value="" />
      </div>

      <div class="full">
        <div class="output">
          <div class="row"><div class="col"><div class="muted">Annual Rent Revenue</div><div id="annualRent" class="big">—</div></div><div class="col"><div class="muted">Vacancy Loss</div><div id="vacLoss" class="big">—</div></div></div>
          <div style="height:10px"></div>
          <div class="row"><div class="col"><div class="muted">Bad Debt</div><div id="badDebt" class="big">—</div></div><div class="col"><div class="muted">Property Mgmt.</div><div id="propMgmt" class="big">—</div></div></div>
          <div style="height:10px"></div>
          <div class="row"><div class="col"><div class="muted">Total Operating Expenses</div><div id="totalExpenses" class="big">—</div></div><div class="col"><div class="muted">NOI</div><div id="noi" class="big">—</div></div></div>
          <div style="height:10px"></div>
          <div class="row"><div class="col"><div class="muted">FMV (by cap rate)</div><div id="fmv" class="big">—</div></div><div class="col"><div class="muted">Seed Total Investment</div><div id="seedTotal" class="big">—</div></div></div>
        </div>
      </div>
    </div>

    <div class="actions">
      <button id="downloadPdf">Download PDF</button>
      <button id="exportCsv">Export CSV</button>
      <button class="secondary" id="reset">Reset to defaults</button>
    </div>

    <p class="note">Tip: yellow fields are editable inputs. You can export to PDF or CSV. Formulas are simplified approximations of your spreadsheet.</p>
  </div>

  <script>
    function fmt(n){if(isNaN(n)||n===null)return '—';return (n<0?'- ':'')+'$'+Math.abs(Number(n).toFixed(2)).toLocaleString();}
    const els={monthlyRent:document.getElementById('monthlyRent'),vacancyPct:document.getElementById('vacancyPct'),badDebtPct:document.getElementById('badDebtPct'),propMgmtPct:document.getElementById('propMgmtPct'),tax:document.getElementById('tax'),insurance:document.getElementById('insurance'),turnover:document.getElementById('turnover'),maintenance:document.getElementById('maintenance'),landscaping:document.getElementById('landscaping'),otherExp:document.getElementById('otherExp'),capRate:document.getElementById('capRate'),seedPP:document.getElementById('seedPP'),renovations:document.getElementById('renovations'),closingCosts:document.getElementById('closingCosts'),annualRent:document.getElementById('annualRent'),vacLoss:document.getElementById('vacLoss'),badDebt:document.getElementById('badDebt'),propMgmt:document.getElementById('propMgmt'),totalExpenses:document.getElementById('totalExpenses'),noi:document.getElementById('noi'),fmv:document.getElementById('fmv'),seedTotal:document.getElementById('seedTotal')};
    Object.values(els).forEach(el=>{if(el&&el.tagName==='INPUT')el.addEventListener('input',compute);});
    document.getElementById('exportCsv').addEventListener('click',exportCsv);
    document.getElementById('reset').addEventListener('click',resetDefaults);
    document.getElementById('downloadPdf').addEventListener('click',downloadPdf);
    const defaults={};document.querySelectorAll('input').forEach(i=>defaults[i.id]=i.value);
    compute();
    function compute(){const monthly=Number(els.monthlyRent.value)||0;const annual=monthly*12;const vacancyPct=Number(els.vacancyPct.value)||0;const badDebtPct=Number(els.badDebtPct.value)||0;const propMgmtPct=Number(els.propMgmtPct.value)||0;const tax=Number(els.tax.value)||0;const insurance=Number(els.insurance.value)||0;const turnover=Number(els.turnover.value)||0;const maintenance=Number(els.maintenance.value)||0;const landscaping=Number(els.landscaping.value)||0;const otherExp=Number(els.otherExp.value)||0;const capRate=Number(els.capRate.value)||0;const seedPP=Number(els.seedPP.value)||0;const renovations=Number(els.renovations.value)||0;const closingCosts=Number(els.closingCosts.value)||0;const vacLoss=-annual*vacancyPct;const badDebt=-annual*badDebtPct;const propMgmt=-annual*propMgmtPct;const normalize=x=>(x>0?-x:x);const totalOpEx=propMgmt+normalize(tax)+normalize(insurance)+normalize(turnover)+normalize(maintenance)+normalize(landscaping)+normalize(otherExp);const noi=annual+vacLoss+badDebt+totalOpEx;const fmv=(capRate>0)?(noi/capRate):NaN;const seedTotal=seedPP+renovations+closingCosts;els.annualRent.textContent=fmt(annual);els.vacLoss.textContent=fmt(vacLoss);els.badDebt.textContent=fmt(badDebt);els.propMgmt.textContent=fmt(propMgmt);els.totalExpenses.textContent=fmt(totalOpEx);els.noi.textContent=fmt(noi);els.fmv.textContent=isNaN(fmv)?'—':fmt(fmv);els.seedTotal.textContent=fmt(seedTotal);}
    function exportCsv(){const data={address:document.getElementById('address').value,city:document.getElementById('city').value,monthlyRent:document.getElementById('monthlyRent').value,annualRent:document.getElementById('annualRent').textContent,vacancyPct:document.getElementById('vacancyPct').value,vacancyLoss:document.getElementById('vacLoss').textContent,badDebtPct:document.getElementById('badDebtPct').value,badDebt:document.getElementById('badDebt').textContent,propMgmtPct:document.getElementById('propMgmtPct').value,propMgmt:document.getElementById('propMgmt').textContent,totalExpenses:document.getElementById('totalExpenses').textContent,noi:document.getElementById('noi').textContent,fmv:document.getElementById('fmv').textContent,seedTotal:document.getElementById('seedTotal').textContent};const csv=Object.keys(data).map(k=>`"${k}","${String(data[k]).replace(/"/g,'""')}"`).join('\n');const blob=new Blob([csv],{type:'text/csv'});const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download='proforma_export.csv';document.body.appendChild(a);a.click();a.remove();URL.revokeObjectURL(url);}
    function resetDefaults(){Object.keys(defaults).forEach(id=>{const el=document.getElementById(id);if(el)el.value=defaults[id];});compute();}
    function downloadPdf(){const element=document.getElementById('calculator');const opt={margin:0.5,filename:`GeorgiaFund_ProForma_${document.getElementById('address').value||'Property'}.pdf`,image:{type:'jpeg',quality:0.98},html2canvas:{scale:2},jsPDF:{unit:'in',format:'letter',orientation:'portrait'}};html2pdf().set(opt).from(element).save();}
  </script>
</body>
</html>
