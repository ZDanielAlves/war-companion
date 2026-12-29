<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cartão - War Companion</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: #020617;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
            padding: 20px;
        }
        .promo-card {
            width: 100%;
            max-width: 400px;
            background: #0f172a;
            background-image:
                radial-gradient(circle at 10% 0%, rgba(220, 38, 38, 0.25), transparent 50%),
                radial-gradient(circle at 90% 100%, rgba(234, 179, 8, 0.22), transparent 50%);
            border: 2px solid #334155;
            border-radius: 24px;
            padding: 24px 20px;
            color: #f8fafc;
            box-shadow: 0 24px 50px rgba(0, 0, 0, 0.7);
            position: relative;
            overflow: hidden;
        }
        .top-badge {
            display: inline-block;
            font-size: 10px;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 0.12em;
            color: #fde047;
            background: rgba(234, 179, 8, 0.14);
            border: 1px solid rgba(250, 204, 21, 0.45);
            padding: 4px 10px;
            border-radius: 999px;
            margin-bottom: 14px;
        }
        .hero {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 12px;
        }
        .shield {
            width: 48px;
            height: 48px;
            border-radius: 14px;
            background: linear-gradient(135deg, #dc2626, #eab308);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 8px 20px rgba(220, 38, 38, 0.4);
            flex-shrink: 0;
        }
        .hero h1 {
            font-size: 24px;
            font-weight: 900;
            line-height: 1.05;
            letter-spacing: -0.02em;
        }
        .hero p {
            font-size: 12px;
            color: #94a3b8;
            font-weight: 600;
            margin-top: 2px;
        }
        .tagline {
            font-size: 14px;
            font-weight: 700;
            color: #e2e8f0;
            line-height: 1.4;
            margin-bottom: 16px;
            padding-bottom: 14px;
            border-bottom: 1px solid rgba(51, 65, 85, 0.8);
        }
        .tagline strong { color: #f87171; }
        .features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 18px;
        }
        .feat {
            background: rgba(30, 41, 59, 0.78);
            border: 1px solid #334155;
            border-radius: 14px;
            padding: 10px;
        }
        .feat-title {
            font-size: 12px;
            font-weight: 800;
            color: #f8fafc;
            margin-bottom: 3px;
        }
        .feat-desc {
            font-size: 10.5px;
            color: #94a3b8;
            line-height: 1.3;
        }
        .cta-box {
            background: linear-gradient(135deg, #dc2626 0%, #991b1b 50%, #ca8a04 100%);
            border-radius: 14px;
            padding: 12px;
            text-align: center;
            border: 1px solid rgba(254, 240, 138, 0.35);
        }
        .cta-box strong {
            display: block;
            font-size: 13px;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: #ffffff;
        }
        .cta-box span {
            display: block;
            font-size: 10.5px;
            color: #fef08a;
            margin-top: 2px;
            font-weight: 600;
        }
    </style>
</head>
<body>
    <div class="promo-card">
        <span class="top-badge">Companion App Oficial da Mesa</span>
        <div class="hero">
            <div class="shield">
                <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M12 2l7 4v6c0 5-3.5 9.5-7 10-3.5-.5-7-5-7-10V6l7-4z"/>
                </svg>
            </div>
            <div>
                <h1>War Companion</h1>
                <p>Menos conta no dedo, mais guerra na mesa.</p>
            </div>
        </div>

        <p class="tagline">
            Chega de dado caindo no chão ou briga por troca de cartas. Resolva batalhas em <strong>1 segundo</strong> com som, vibração e sala ao vivo.
        </p>

        <div class="features">
            <div class="feat">
                <div class="feat-title">🎲 Dados Auditáveis</div>
                <div class="feat-desc">Ordenação automática, empates na defesa e caveirinhas de baixas.</div>
            </div>
            <div class="feat">
                <div class="feat-title">💥 Efeitos Épicos</div>
                <div class="feat-desc">Blitzkrieg, Muralha Divina, Estalingrado e Massacre com som e tela tremendo.</div>
            </div>
            <div class="feat">
                <div class="feat-title">📡 Sala ao Vivo</div>
                <div class="feat-desc">Conecte celulares da mesa via QR Code sem instalar nada.</div>
            </div>
            <div class="feat">
                <div class="feat-title">🧮 Reforços & Trocas</div>
                <div class="feat-desc">Soma territórios, continentes, sequência de trocas e cronômetro.</div>
            </div>
        </div>

        <div class="cta-box">
            <strong>100% Gratuito • Direto no Navegador</strong>
            <span>Acesse o link abaixo para entrar na partida</span>
        </div>
    </div>
</body>
</html>
