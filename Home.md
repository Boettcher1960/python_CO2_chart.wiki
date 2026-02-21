Welcome to the python_CO2_chart wiki!

1. start Visual Studio Code
2. open folder with Visual Studio Code
3. open file 41d_CO2_T master.py
4. run
5. a CO2 chart is produced as png

<div class="relative basis-auto flex-col -mb-(--composer-overlap-px) [--composer-overlap-px:28px] grow flex"><div class="flex flex-col text-sm pb-25"><article class="text-token-text-primary w-full focus:outline-none [--shadow-height:45px] has-data-writing-block:pointer-events-none has-data-writing-block:-mt-(--shadow-height) has-data-writing-block:pt-(--shadow-height) [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" tabindex="-1" dir="auto" data-turn-id="request-WEB:7c2c4d87-b854-4047-990c-3ecea725e5af-24" data-testid="conversation-turn-50" data-scroll-anchor="true" data-turn="assistant"><div class="text-base my-auto mx-auto pb-10 [--thread-content-margin:--spacing(4)] @w-sm/main:[--thread-content-margin:--spacing(6)] @w-lg/main:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn" tabindex="-1"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="16828b81-3507-453a-9a28-bba54d77a2ec" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-1" data-message-model-slug="gpt-5-2"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[1px]"><div class="markdown prose dark:prose-invert w-full wrap-break-word light markdown-new-styling"><p data-start="0" data-end="118">Here is your <strong data-start="13" data-end="39">GitHub-ready README.md</strong> version — clean Markdown, structured, and ready to paste into your repository.</p>
<hr data-start="120" data-end="123">
<h1 data-start="125" data-end="165">📈 CO₂ &amp; Temperature Chart (1960–2025)</h1>
<p data-start="167" data-end="261">Python visualization of atmospheric CO₂ concentrations (Mauna Loa) with optional overlays for:</p>
<ul data-start="263" data-end="380">
<li data-start="263" data-end="300">
<p data-start="265" data-end="300">📊 Yearly CO₂ growth (delta bars)</p>
</li>
<li data-start="301" data-end="324">
<p data-start="303" data-end="324">👤 World population</p>
</li>
<li data-start="325" data-end="350">
<p data-start="327" data-end="350">🧮 Modeled CO₂ curves</p>
</li>
<li data-start="351" data-end="380">
<p data-start="353" data-end="380">🌡 Temperature projection</p>
</li>
</ul>
<p data-start="382" data-end="450">Repository:<br data-start="393" data-end="396">
👉 <a data-start="399" data-end="448" rel="noopener" target="_new" class="decorated-link" href="https://github.com/Boettcher1960/python_CO2_chart">https://github.com/Boettcher1960/python_CO2_chart<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-c9exbsc1.svg#304883" fill="currentColor"></use></svg></span></a></p>
<hr data-start="452" data-end="455">
<h2 data-start="457" data-end="471">📌 Overview</h2>
<p data-start="473" data-end="561">This script generates a customizable dual-axis (and optional triple-axis) chart showing:</p>
<ul data-start="563" data-end="767">
<li data-start="563" data-end="606">
<p data-start="565" data-end="606"><strong data-start="565" data-end="604">Annual mean CO₂ concentration (ppm)</strong></p>
</li>
<li data-start="607" data-end="649">
<p data-start="609" data-end="649"><strong data-start="609" data-end="647">Modeled CO₂ curves (quadratic fit)</strong></p>
</li>
<li data-start="650" data-end="683">
<p data-start="652" data-end="683"><strong data-start="652" data-end="681">Year-to-year CO₂ increase</strong></p>
</li>
<li data-start="684" data-end="725">
<p data-start="686" data-end="725"><strong data-start="686" data-end="723">World population trend (optional)</strong></p>
</li>
<li data-start="726" data-end="767">
<p data-start="728" data-end="767"><strong data-start="728" data-end="765">Temperature projection (optional)</strong></p>
</li>
</ul>
<p data-start="769" data-end="802">Primary time range: <strong data-start="789" data-end="802">1960–2025</strong></p>
<p data-start="804" data-end="904">The script is designed for experimentation, visualization, and comparison of atmospheric CO₂ trends.</p>
<hr data-start="906" data-end="909">
<h2 data-start="911" data-end="929">🛠 Requirements</h2>
<pre class="overflow-visible! px-0!" data-start="931" data-end="978"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install matplotlib pandas numpy
</span></span></code></div></div></pre>
<p data-start="980" data-end="1004">Python 3.9+ recommended.</p>
<hr data-start="1006" data-end="1009">
<h2 data-start="1011" data-end="1027">▶️ How to Run</h2>
<pre class="overflow-visible! px-0!" data-start="1029" data-end="1070"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python3 </span><span><span class="hljs-string">"41d_CO2_T master.py"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1072" data-end="1075">
<h2 data-start="1077" data-end="1101">⚙️ Plot Configuration</h2>
<p data-start="1103" data-end="1181">At the top of the script, you can enable or disable plot elements using flags:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Variable | Description | Values
-- | -- | --
plot1_Mauna_Loa_ | Main CO₂ curve | 0 = off, 1 = on
plot3_delta_CO2_red_bars | Yearly CO₂ increase bars | 0 = off, 1 = on
Kurve2_population_on | World population overlay | 0 = off, 1 = on
plot4_CO2_orange2025 | Quadratic CO₂ model curve | 0 = off, >0 = on
Kurve5_Glen_delta_on | Difference curve (actual − model) | 0 = off
plot6_Glen_CO2_on | Additional modeled CO₂ curve | 0 = off
plot7_temperature | Temperature projection | 0 = off

</div></div>
<p data-start="1733" data-end="1741">Example:</p>
<pre class="overflow-visible! px-0!" data-start="1743" data-end="1828"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>plot1_Mauna_Loa_ = </span><span><span class="hljs-number">1</span></span><span>
plot3_delta_CO2_red_bars = </span><span><span class="hljs-number">1</span></span><span>
plot7_temperature = </span><span><span class="hljs-number">4</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1830" data-end="1833">
<h2 data-start="1835" data-end="1853">📊 Data Sources</h2>
<h3 data-start="1855" data-end="1867">CO₂ Data</h3>
<p data-start="1868" data-end="1935">Annual mean CO₂ values (ppm) from <strong data-start="1902" data-end="1927">Mauna Loa Observatory</strong> (NOAA).</p>
<p data-start="1937" data-end="1969">Included directly in the script:</p>
<pre class="overflow-visible! px-0!" data-start="1971" data-end="2044"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>co2_values1 = [</span><span><span class="hljs-number">316.91</span></span><span>, </span><span><span class="hljs-number">317.64</span></span><span>, </span><span><span class="hljs-number">318.45</span></span><span>, ..., </span><span><span class="hljs-number">424.61</span></span><span>, </span><span><span class="hljs-number">428.26</span></span><span>]
</span></span></code></div></div></pre>
<h3 data-start="2046" data-end="2076">Population Data (Optional)</h3>
<p data-start="2077" data-end="2165">Loaded from a CSV file (e.g. <code data-start="2106" data-end="2123">population4.csv</code>) containing world population in billions.</p>
<h3 data-start="2167" data-end="2188">Temperature Model</h3>
<p data-start="2189" data-end="2235">The script includes a quadratic approximation:</p>
<pre class="overflow-visible! px-0!" data-start="2237" data-end="2308"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>0.000617965091650558</span><span><span class="hljs-emphasis">*t² - 2.45858656778789*</span></span><span>t + 2446.05792853123
</span></span></code></div></div></pre>
<p data-start="2310" data-end="2358">Used to illustrate projected temperature trends.</p>
<hr data-start="2360" data-end="2363">
<h2 data-start="2365" data-end="2395">📐 Mathematical Models Used</h2>
<h3 data-start="2397" data-end="2420">CO₂ Quadratic Model</h3>
<pre class="overflow-visible! px-0!" data-start="2422" data-end="2477"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CO₂(t) = 0.0132251 * t² - 51.0337 * t + 49536.7
</span></span></code></div></div></pre>
<p data-start="2479" data-end="2487">Used to:</p>
<ul data-start="2488" data-end="2566">
<li data-start="2488" data-end="2517">
<p data-start="2490" data-end="2517">Compare real vs modeled CO₂</p>
</li>
<li data-start="2518" data-end="2542">
<p data-start="2520" data-end="2542">Plot difference curves</p>
</li>
<li data-start="2543" data-end="2566">
<p data-start="2545" data-end="2566">Project forward trend</p>
</li>
</ul>
<hr data-start="2568" data-end="2571">
<h2 data-start="2573" data-end="2593">🖼 Output Example</h2>
<p data-start="2595" data-end="2615">The script produces:</p>
<ul data-start="2617" data-end="2837">
<li data-start="2617" data-end="2656">
<p data-start="2619" data-end="2656">Left Y-Axis → CO₂ concentration (ppm)</p>
</li>
<li data-start="2657" data-end="2708">
<p data-start="2659" data-end="2708">Optional Right Y-Axis → Population or temperature</p>
</li>
<li data-start="2709" data-end="2751">
<p data-start="2711" data-end="2751">Optional bar chart → Annual CO₂ increase</p>
</li>
<li data-start="2752" data-end="2788">
<p data-start="2754" data-end="2788">Configurable grid and tick spacing</p>
</li>
<li data-start="2789" data-end="2837">
<p data-start="2791" data-end="2837">Multiple axis support via <code data-start="2817" data-end="2837">matplotlib.twinx()</code></p>
</li>
</ul>
<hr data-start="2839" data-end="2842">
<h2 data-start="2844" data-end="2864">📁 File Structure</h2>
<pre class="overflow-visible! px-0!" data-start="2866" data-end="2931"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-number">41</span></span><span>d_CO2_T master.py
population</span><span><span class="hljs-number">4.</span></span><span><span class="hljs-built_in">csv</span></span><span>  (optional)
README.md
</span></span></code></div></div></pre>
<hr data-start="2933" data-end="2936">
<h2 data-start="2938" data-end="2973">🔍 How It Works (Execution Flow)</h2>
<ol data-start="2975" data-end="3246">
<li data-start="2975" data-end="3028">
<p data-start="2978" data-end="3028">Import libraries (<code data-start="2996" data-end="3008">matplotlib</code>, <code data-start="3010" data-end="3018">pandas</code>, <code data-start="3020" data-end="3027">numpy</code>)</p>
</li>
<li data-start="3029" data-end="3055">
<p data-start="3032" data-end="3055">Set configuration flags</p>
</li>
<li data-start="3056" data-end="3076">
<p data-start="3059" data-end="3076">Define year range</p>
</li>
<li data-start="3077" data-end="3095">
<p data-start="3080" data-end="3095">Load CO₂ values</p>
</li>
<li data-start="3096" data-end="3121">
<p data-start="3099" data-end="3121">Build Pandas DataFrame</p>
</li>
<li data-start="3122" data-end="3158">
<p data-start="3125" data-end="3158">Create Matplotlib figure and axes</p>
</li>
<li data-start="3159" data-end="3187">
<p data-start="3162" data-end="3187">Plot selected curves/bars</p>
</li>
<li data-start="3188" data-end="3218">
<p data-start="3191" data-end="3218">Format axes, ticks, legends</p>
</li>
<li data-start="3219" data-end="3246">
<p data-start="3222" data-end="3246">Show final visualization</p>
</li>
</ol>
<hr data-start="3248" data-end="3251">
<h2 data-start="3253" data-end="3266">🎯 Purpose</h2>
<p data-start="3268" data-end="3297">This project is intended for:</p>
<ul data-start="3299" data-end="3447">
<li data-start="3299" data-end="3327">
<p data-start="3301" data-end="3327">Climate data visualization</p>
</li>
<li data-start="3328" data-end="3348">
<p data-start="3330" data-end="3348">CO₂ trend analysis</p>
</li>
<li data-start="3349" data-end="3387">
<p data-start="3351" data-end="3387">Comparing measured vs modeled curves</p>
</li>
<li data-start="3388" data-end="3447">
<p data-start="3390" data-end="3447">Educational demonstration of long-term atmospheric change</p>
</li>
</ul>
<hr data-start="3449" data-end="3452">
<h2 data-start="3454" data-end="3467">📜 License</h2>
<p data-start="3469" data-end="3532">Add your preferred license here (MIT recommended for open use).</p>
<hr data-start="3534" data-end="3537">
<p data-start="3539" data-end="3565">If you'd like, I can also:</p>
<ul data-start="3567" data-end="3736" data-is-last-node="" data-is-only-node="">
<li data-start="3567" data-end="3611">
<p data-start="3569" data-end="3611">Add badges (Python version, license, etc.)</p>
</li>
<li data-start="3612" data-end="3649">
<p data-start="3614" data-end="3649">Create a clean project banner image</p>
</li>
<li data-start="3650" data-end="3695">
<p data-start="3652" data-end="3695">Refactor your script into a modular version</p>
</li>
<li data-start="3696" data-end="3736" data-is-last-node="">
<p data-start="3698" data-end="3736" data-is-last-node="">Convert it into a Streamlit web app 🌍</p>
</li>
</ul></div></div></div></div><div class="z-0 flex min-h-[46px] justify-start"></div><div class="mt-3 w-full empty:hidden"><div class="text-center"></div></div></div></div></article></div><div aria-hidden="true" data-edge="true" class="pointer-events-none h-px w-px absolute bottom-0"></div></div><div id="thread-bottom-container" class="sticky bottom-0 group/thread-bottom-container relative isolate z-10 w-full basis-auto has-data-has-thread-error:pt-2 has-data-has-thread-error:[box-shadow:var(--sharp-edge-bottom-shadow)] md:border-transparent md:pt-0 dark:border-white/20 md:dark:border-transparent print:hidden content-fade single-line flex flex-col"><div class="relative h-0"></div><div id="thread-bottom"><div class="text-base mx-auto [--thread-content-margin:--spacing(4)] @w-sm/main:[--thread-content-margin:--spacing(6)] @w-lg/main:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 mb-4"><div class="flex justify-center empty:hidden"></div><div class="pointer-events-auto relative z-1 flex h-(--composer-container-height,100%) max-w-full flex-(--composer-container-flex,1) flex-col"><button type="button" class="invisible absolute self-center" aria-hidden="true" tabindex="-1" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_R_2eej5a58ltd33ih6kcm_" data-state="closed" name="context-connector-pasted-link-popover-trigger"></button><div class="absolute start-0 end-0 bottom-full z-20"></div><form class="group/composer w-full" data-type="unified-composer"><div class="hidden"><input multiple="" type="file" tabindex="-1"></div><div class=""><div class="bg-token-bg-primary corner-superellipse/1.1 cursor-text overflow-clip bg-clip-padding p-2.5 contain-inline-size motion-safe:transition-colors motion-safe:duration-200 motion-safe:ease-in-out dark:bg-[#303030] grid grid-cols-[auto_1fr_auto] [grid-template-areas:'header_header_header'_'leading_primary_trailing'_'._footer_.'] group-data-expanded/composer:[grid-template-areas:'header_header_header'_'primary_primary_primary'_'leading_footer_trailing'] shadow-short" data-composer-surface="true"><div class="-my-2.5 flex min-h-14 items-center overflow-x-hidden px-1.5 [grid-area:primary] group-data-expanded/composer:mb-0 group-data-expanded/composer:px-2.5"><div class="wcDTda_prosemirror-parent text-token-text-primary max-h-[max(30svh,5rem)] max-h-52 min-h-[var(--deep-research-composer-extra-height,unset)] flex-1 overflow-auto [scrollbar-width:thin] default-browser vertical-scroll-fade-mask"><textarea class="wcDTda_fallbackTextarea" name="prompt-textarea" autofocus="" placeholder="Stelle irgendeine Frage" data-virtualkeyboard="true"></textarea><div contenteditable="true" translate="no" class="ProseMirror" id="prompt-textarea" data-virtualkeyboard="true"></div></div></div></div></div></form></div></div></div></div></div>