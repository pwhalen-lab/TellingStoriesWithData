<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Environmental impacts of U.S. food waste</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@3.19.0/dist/tabler-icons.min.css">
<style>
  body { margin: 0; padding: 2rem 1rem; background: #fff; color: #000; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
  .wrap { max-width: 720px; margin: 0 auto; }
  .sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
  .eyebrow { font-size: 13px; color: #444; margin: 0 0 4px; }
  .title { font-size: 18px; font-weight: 500; margin: 0 0 1rem; line-height: 1.4; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 12px; }
  .tile { background: #fff; color: #000; border: 1px solid #d4d4d4; border-radius: 0; padding: 1rem 1.25rem; }
  .label { display: flex; align-items: center; gap: 8px; font-size: 13px; color: #000; }
  .label i { font-size: 22px; }
  .big { font-family: Georgia, "Times New Roman", serif; font-size: 52px; line-height: 1.1; margin: 10px 0 2px; font-variant-numeric: lining-nums tabular-nums; }
  .unit { font-size: 15px; }
  .unit span { font-weight: 500; }
  .note { font-size: 13px; margin-top: 6px; }
  .note span { font-weight: 500; }
  .squares { display: flex; flex-wrap: wrap; gap: 3px; margin-top: 12px; }
  .squares span { width: 10px; height: 10px; border-radius: 0; background: #f47a1f; }
  .source { font-size: 12px; color: #444; margin: 12px 0 0; }
</style>
</head>
<body>
<div class="wrap">
  <h2 class="sr-only">Four square tiles showing the yearly footprint of U.S. food loss and waste: emissions of more than 42 coal-fired power plants, water and energy for more than 50 million homes, 14 billion pounds of fertilizer, and 140 million acres of agricultural land.</h2>
  <p class="eyebrow">Environmental impacts of U.S. food waste</p>
  <p class="title">What resources go into a year of food loss and waste in the U.S.?</p>

  <div class="grid">
    <div class="tile">
      <div class="label"><i class="ti ti-building-factory-2" style="color:#0b3d1e" aria-hidden="true"></i>Greenhouse gas emissions of</div>
      <div class="big" style="color:#0b3d1e">42+</div>
      <div class="unit"><span style="color:#0b3d1e">coal-fired power plants</span></div>
      <div class="squares" id="plants" aria-hidden="true"></div>
    </div>

    <div class="tile">
      <div class="label"><i class="ti ti-home-bolt" style="color:#1b6b35" aria-hidden="true"></i>Enough water and energy to supply</div>
      <div class="big" style="color:#1b6b35">50M+</div>
      <div class="unit"><span style="color:#1b6b35">homes</span></div>
      <div class="squares" id="homes" aria-hidden="true"></div>
    </div>

    <div class="tile">
      <div class="label"><i class="ti ti-plant-2" style="color:#2e8b4e" aria-hidden="true"></i>Fertilizer</div>
      <div class="big" style="color:#2e8b4e">14B lb</div>
      <div class="unit"><span style="color:#2e8b4e">about 6.35 million metric tons</span></div>
      <div class="note">Equal to the amount used to grow <span>all plant-based foods</span> for U.S. consumption</div>
    </div>

    <div class="tile">
      <div class="label"><i class="ti ti-map-2" style="color:#4fae6e" aria-hidden="true"></i>Agricultural land</div>
      <div class="big" style="color:#3a9a5a">140M</div>
      <div class="unit"><span style="color:#3a9a5a">acres (560,000 km²)</span></div>
      <div class="note">An area the size of <span>California and New York</span> combined</div>
    </div>
  </div>

  <p class="source">Source: U.S. Environmental Protection Agency, From Farm to Kitchen (2021). Squares are illustrative: 42 for coal plants, 50 for millions of homes.</p>
</div>

<script>
function fill(id, n) {
  var el = document.getElementById(id);
  for (var i = 0; i < n; i++) el.appendChild(document.createElement('span'));
}
fill('plants', 42);
fill('homes', 50);
</script>
</body>
</html>
