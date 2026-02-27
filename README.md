# oceangrid
oceangrid 
<section class="hero-video">
    <video autoplay muted loop id="portVideo">
        <source src="https://assets.mixkit.co/videos/preview/mixkit-container-ship-at-sea-34440-large.mp4" type="video/mp4">
    </video>
    <div class="hero-overlay">
        <h2>IA en Movimiento: Optimización de Atraque</h2>
        <p>Algoritmos predictivos gestionando el flujo de +500 TEUs por hora.</p>
    </div>
</section>

<section class="analytics-section">
    <div class="chart-container">
        <h3>Flujo de Carga (Mensual)</h3>
        <canvas id="cargoChart"></canvas> </div>
    
    <div class="live-feed">
        <h3>Cámaras de Seguridad IoT (Live)</h3>
        <div class="video-grid">
            <div class="cam-box"><span class="label">Muelle Norte</span></div>
            <div class="cam-box"><span class="label">Puerta 4 - Acceso</span></div>
        </div>
    </div>
</section>
/* Efecto de Video Background */
.hero-video {
    position: relative;
    height: 300px;
    border-radius: 15px;
    overflow: hidden;
    margin-bottom: 30px;
}

#portVideo {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(10, 14, 20, 0.6);
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding-left: 40px;
}

/* Glassmorphism para los contenedores de datos */
.chart-container, .live-feed {
    background: rgba(22, 27, 34, 0.7);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    padding: 20px;
    border-radius: 12px;
}

.analytics-section {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 20px;
}

.cam-box {
    background: #000;
    height: 120px;
    margin-top: 10px;
    border: 1px solid var(--accent-blue);
    display: flex;
    align-items: flex-end;
    padding: 10px;
}

.label { font-size: 0.7rem; color: var(--accent-blue); font-weight: bold; }
// Gráfico de rendimiento de carga
const ctx = document.getElementById('cargoChart').getContext('2d');
const cargoChart = new Chart(ctx, {
    type: 'line',
    data: {
        labels: ['00:00', '04:00', '08:00', '12:00', '16:00', '20:00'],
        datasets: [{
            label: 'TEUs Procesados',
            data: [120, 190, 300, 250, 400, 350],
            borderColor: '#00d4ff',
            backgroundColor: 'rgba(0, 212, 255, 0.1)',
            fill: true,
            tension: 0.4
        }]
    },
    options: {
        responsive: true,
        plugins: { legend: { display: false } },
        scales: { y: { grid: { color: '#30363d' } } }
    }
});

// Función para simular logs de eventos en tiempo real
function addLiveLog() {
    const events = [
        "Buque Maersk-Z7 ingresando a Muelle 3",
        "Grúa STS-04: Mantenimiento preventivo completado",
        "IA: Optimización de ruta sugerida para camiones en Puerta 2",
        "Alerta: Incremento de viento detectado (25 nudos)"
    ];
    console.log(`[LOG ${new Date().toLocaleTimeString()}] ${events[Math.floor(Math.random()*events.length)]}`);
}

setInterval(addLiveLog, 8000);
