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

<h2>🧰 2. Detección de servicios y sistemas</h2>

Comando | Descripción
-- | --
nmap -sV <ip> | Detecta versión de servicios
nmap -O <ip> | Intenta detectar sistema operativo
nmap -sC <ip> | Ejecuta scripts NSE por defecto
nmap -A <ip> | Escaneo completo (versión + OS + traceroute)

<h2>⚡ 3. Velocidad y rendimiento</h2>

Comando | Descripción
-- | --
nmap -T4 <ip> | Velocidad rápida, sin ser muy ruidoso
nmap -T5 <ip> | Muy rápido, pero más detectable
nmap -v, -vv | Verbosidad (info adicional en pantalla)

<h2>📝 4. Salida y reporting</h2>

Comando | Descripción
-- | --
nmap -oN scan.txt <ip> | Guarda salida en texto plano
nmap -oX scan.xml <ip> | Guarda en formato XML
nmap -oA resultado <ip> | Guarda en varios formatos (.nmap, .xml, .gnmap)


<!-- notionvc: 2aa3da99-4dac-4707-a8ad-eb317a5ee5f1 -->

<!-- notionvc: 1fd2fc7d-d2ef-42d9-bc87-1c5058eb1be3 -->
<!-- notionvc: a4791f73-eb19-4dd5-881a-3e3bbd22e546 -->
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