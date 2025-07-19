<h1>🛡️ Nmap – Blue Team Cheat Sheet</h1>
<p><em>Reconocimiento, detección y análisis de red como defensor</em></p>
<hr>
<h2>🎯 1. Escaneos básicos</h2>

Comando | Descripción
-- | --
nmap <ip> | Escaneo por defecto (TCP SYN + ping)
nmap -Pn <ip> | Desactiva ping (útil si filtra ICMP)
nmap -sS <ip> | Escaneo SYN (rápido y sigiloso)
nmap -p- <ip> | Escanea todos los puertos (1–65535)
nmap -p 22,80,443 <ip> | Escaneo selectivo de puertos


<hr>
<h2>🔍 5. Casos de uso defensivos (Blue Team)</h2>
<h3>✅ Analizar exposición de un host</h3>
<pre><code class="language-bash">nmap -sV -p- -Pn &lt;ip&gt;

</code></pre>
<h3>✅ Auditar red interna</h3>
<pre><code class="language-bash">nmap -sS -T4 -F 192.168.1.0/24

</code></pre>
<p>✅ Buscar vulnerabilidades</p>
<pre><code class="language-bash">nmap -sV --script vuln &lt;ip&gt;
</code></pre>
<p>✅ Comparar escaneos (antes/después)</p>
<pre><code class="language-bash">nmap -oA antes &lt;ip&gt;
# realizar cambio...
nmap -oA despues &lt;ip&gt;
diff antes.nmap despues.nmap

</code></pre>
<!-- notionvc: 057beab1-cf91-4727-9a4a-69948084fdd3 -->