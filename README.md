<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>4° Rural Bike Lobería | Crono Sudeste</title>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --color-amarillo: #f4c430;
            --color-rojo: #d62828;
            --color-azul: #1d4ed8;
            --color-oscuro: #14171c;
            --color-oscuro-card: #1e232b;
            --color-fondo: #f3f4f6;
            --color-tarjeta: #ffffff;
            --color-texto: #111827;
            --color-gris: #4b5563;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', sans-serif; }
        body { background-color: var(--color-fondo); color: var(--color-texto); line-height: 1.5; }

        .top-banner {
            background-color: var(--color-oscuro);
            color: var(--color-amarillo);
            text-align: center;
            padding: 10px 15px;
            font-size: 0.9rem;
            font-weight: 800;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            border-bottom: 3px solid var(--color-amarillo);
        }

        header {
            background: var(--color-tarjeta);
            padding: 14px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 12px rgba(0,0,0,0.06);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .brand { display: flex; align-items: center; gap: 12px; font-weight: 900; font-size: 1.25rem; text-decoration: none; color: var(--color-oscuro); font-style: italic; }
        .brand img { height: 42px; width: auto; background: var(--color-oscuro); padding: 4px 8px; border-radius: 6px; }
        .nav-links { display: flex; gap: 22px; align-items: center; }
        .nav-links a { text-decoration: none; color: var(--color-texto); font-weight: 600; font-size: 0.95rem; }
        .btn-contacto {
            background-color: var(--color-amarillo);
            color: var(--color-oscuro) !important;
            padding: 9px 20px;
            border-radius: 25px;
            font-weight: 800 !important;
        }

        .evento-hero {
            background: linear-gradient(135deg, var(--color-oscuro) 0%, #242b35 100%);
            color: #ffffff;
            padding: 35px 5%;
            border-bottom: 4px solid var(--color-amarillo);
        }
        .hero-inner { max-width: 1150px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 20px; }
        .badge-aniversario {
            display: inline-block;
            background: var(--color-amarillo);
            color: var(--color-oscuro);
            font-weight: 800;
            font-size: 0.8rem;
            padding: 4px 12px;
            border-radius: 20px;
            text-transform: uppercase;
            margin-bottom: 8px;
        }
        .hero-title h1 { font-size: 2.3rem; font-weight: 900; line-height: 1.1; text-transform: uppercase; }
        .hero-title p { color: #d1d5db; margin-top: 6px; font-size: 1.05rem; }
        .hero-pills { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 14px; }
        .pill { background: rgba(255,255,255,0.1); padding: 6px 12px; border-radius: 8px; font-size: 0.85rem; font-weight: 600; color: #f3f4f6; }

        .container { max-width: 1150px; margin: 35px auto; padding: 0 20px; }
        .hidden { display: none !important; }

        .grid-paso1 { display: grid; grid-template-columns: 1.15fr 1fr; gap: 35px; align-items: start; }
        @media (max-width: 850px) { .grid-paso1 { grid-template-columns: 1fr; } .nav-links { display: none; } .hero-title h1 { font-size: 1.8rem; } }

        .card-categoria {
            background-color: var(--color-oscuro);
            color: #ffffff;
            padding: 32px;
            border-radius: 16px;
            box-shadow: 0 12px 30px rgba(0,0,0,0.15);
        }
        .card-categoria h2 { font-size: 2rem; margin-bottom: 22px; font-weight: 900; color: var(--color-amarillo); }
        .step-label { font-weight: 700; margin-bottom: 10px; display: block; font-size: 1rem; color: #e5e7eb; }

        .options-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 24px; }
        @media (max-width: 500px) { .options-grid { grid-template-columns: 1fr; } }
        .options-rama { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 24px; }
        
        .opt-btn {
            background: var(--color-oscuro-card);
            border: 2px solid #2e3642;
            color: #fff;
            padding: 14px 10px;
            border-radius: 12px;
            cursor: pointer;
            text-align: center;
            transition: all 0.2s;
        }
        .opt-btn strong { display: block; font-size: 1rem; margin-bottom: 2px; }
        .opt-btn span { font-size: 0.8rem; color: #9ca3af; font-weight: 600; }

        .opt-btn.active[data-tipo="princ"] { background: var(--color-amarillo); color: var(--color-oscuro); border-color: var(--color-amarillo); }
        .opt-btn.active[data-tipo="princ"] span { color: var(--color-oscuro); }

        .opt-btn.active[data-tipo="promo"] { background: var(--color-rojo); color: #fff; border-color: var(--color-rojo); }
        .opt-btn.active[data-tipo="promo"] span { color: #fee2e2; }

        .opt-btn.active[data-tipo="comp"] { background: var(--color-azul); color: #fff; border-color: var(--color-azul); }
        .opt-btn.active[data-tipo="comp"] span { color: #dbeafe; }

        .opt-btn.active.rama-btn { background: var(--color-amarillo); color: var(--color-oscuro); border-color: var(--color-amarillo); }

        .input-anio {
            width: 100%;
            padding: 14px 16px;
            border-radius: 10px;
            border: 2px solid #2e3642;
            background: #ffffff;
            color: var(--color-oscuro);
            font-size: 1.15rem;
            font-weight: 700;
            margin-bottom: 20px;
        }

        .resultado-box {
            background-color: var(--color-amarillo);
            color: var(--color-oscuro);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 22px;
        }
        .resultado-box h3 { font-size: 1.75rem; font-weight: 900; margin-bottom: 4px; }
        .resultado-box p { font-size: 0.95rem; font-weight: 600; }

        .btn-inscribirme {
            width: 100%;
            padding: 16px;
            border-radius: 30px;
            border: none;
            background-color: #ffffff;
            color: var(--color-oscuro);
            font-size: 1.1rem;
            font-weight: 900;
            cursor: pointer;
            transition: transform 0.15s;
            text-transform: uppercase;
        }
        .btn-inscribirme:hover { transform: scale(1.02); background-color: var(--color-amarillo); }

        .costos-section h2 { font-size: 2.1rem; font-weight: 900; margin-bottom: 8px; }
        .costos-sub { color: var(--color-gris); font-weight: 600; margin-bottom: 20px; }

        .precio-card-unica {
            background: var(--color-tarjeta);
            padding: 28px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.05);
            border: 1px solid #e5e7eb;
        }
        .precio-fila {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 0;
            border-bottom: 1px solid #f3f4f6;
        }
        .precio-fila:last-child { border-bottom: none; }
        .cat-tag {
            display: inline-block;
            padding: 5px 14px;
            border-radius: 6px;
            font-weight: 800;
            font-size: 0.95rem;
            text-transform: uppercase;
        }
        .tag-princ { background: var(--color-amarillo); color: var(--color-oscuro); }
        .tag-promo { background: var(--color-rojo); color: #ffffff; }
        .tag-comp { background: var(--color-azul); color: #ffffff; }
        .cat-dist { display: block; font-size: 0.85rem; color: var(--color-gris); margin-top: 4px; font-weight: 600; }
        .precio-valor { font-size: 1.75rem; font-weight: 900; color: var(--color-oscuro); }

        .incluye-box {
            margin-top: 20px;
            background: #fffbeb;
            border: 1px solid #fde68a;
            padding: 18px;
            border-radius: 12px;
            font-size: 0.9rem;
            color: #78350f;
        }
        .incluye-box strong { display: block; margin-bottom: 6px; font-size: 0.95rem; color: var(--color-oscuro); }

        .card-paso {
            max-width: 650px;
            margin: 0 auto;
            background: var(--color-tarjeta);
            padding: 36px;
            border-radius: 16px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.06);
        }
        .monto-gigante { font-size: 3.2rem; font-weight: 900; margin: 8px 0; color: var(--color-oscuro); }
        
        .datos-banco { margin: 22px 0; border-top: 1px solid #e5e7eb; border-bottom: 1px solid #e5e7eb; padding: 18px 0; }
        .fila-dato { display: flex; align-items: center; margin-bottom: 14px; gap: 15px; flex-wrap: wrap; }
        .fila-dato label { width: 80px; font-weight: 700; color: var(--color-gris); }
        .fila-dato span { font-size: 1.05rem; font-weight: 700; word-break: break-all; }
        
        .btn-copiar {
            background: #f3f4f6;
            border: 1px solid #d1d5db;
            padding: 5px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 700;
            cursor: pointer;
        }
        .btn-copiar:hover { background: var(--color-amarillo); border-color: var(--color-amarillo); }

