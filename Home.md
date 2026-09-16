
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>G Lopes Construções | Ipu - CE</title>

    <meta name="description"
          content="G Lopes Construções - Materiais para construção em Ipu - Ceará. Tudo para sua obra.">

    <style>

        /* =========================================
           CONFIGURAÇÕES GERAIS
        ========================================= */

        :root {
            --azul-claro:#256aaa;
            --azul-marinho: hsla(221, 63%, 51%, 0.993);
            --preto: #1a7fc2;
            --escuro: #1680e2;
            --escuro-2: #1b94cc;
            --branco: #ffffff;
            --cinza: #667085;
            --cinza-claro: #f5f6f8;
            --borda: #e5e7eb;
            --verde: #25d366;
            --sombra: 0 15px 40px rgba(0, 0, 0, 0.10);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: var(--branco);
            color: var(--preto);
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        button,
        input,
        textarea,
        select {
            font-family: inherit;
        }

        button {
            cursor: pointer;
        }

        /* =========================================
           LOADING
        ========================================= */

        #loading {
            position: fixed;
            inset: 0;
            background: var(--preto);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: 0.5s;
        }

        #loading.hidden {
            opacity: 0;
            visibility: hidden;
        }

        .loader {
            width: 75px;
            height: 75px;
            border: 5px solid rgba(255,255,255,0.15);
            border-top-color: var(--laranja);
            border-radius: 50%;
            animation: girar 1s linear infinite;
            margin-bottom: 20px;
        }

        .loader-title {
            color: white;
            font-size: 21px;
            font-weight: bold;
        }

        .loader-subtitle {
            color: #999;
            margin-top: 6px;
            font-size: 13px;
        }

        @keyframes girar {
            to {
                transform: rotate(360deg);
            }
        }

        /* =========================================
           HEADER
        ========================================= */

        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 76px;
            background: rgba(9, 11, 16, 0.95);
            backdrop-filter: blur(12px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255,255,255,0.08);
        }

        .nav {
            max-width: 1200px;
            height: 100%;
            margin: auto;
            padding: 0 20px;

            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        /* LOGO */

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            color: white;
        }

        .logo-icon {
            width: 45px;
            height: 45px;
            border-radius: 10px;
            background: var(--laranja);

            display: flex;
            align-items: center;
            justify-content: center;

            font-size: 20px;
            font-weight: 900;
        }

        .logo-text strong {
            display: block;
            font-size: 17px;
        }

        .logo-text small {
            display: block;
            color: #aaa;
            font-size: 11px;
            margin-top: 3px;
        }

        /* MENU */

        nav {
            display: flex;
            align-items: center;
            gap: 27px;
        }

        nav a {
            color: #ddd;
            font-size: 14px;
            transition: 0.3s;
        }

        nav a:hover {
            color: var(--laranja);
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .cart-button {
            border: 0;
            background: var(--laranja);
            color: white;
            padding: 11px 16px;
            border-radius: 8px;
            font-weight: bold;
            transition: 0.3s;
        }

        .cart-button:hover {
            background: var(--laranja-escuro);
            transform: translateY(-2px);
        }

        .menu-button {
            display: none;
            border: 0;
            background: transparent;
            color: white;
            font-size: 28px;
        }

        /* =========================================
           HERO
        ========================================= */

        .hero {
            min-height: 720px;
            padding: 150px 20px 80px;

            display: flex;
            align-items: center;

            position: relative;

            background:
                linear-gradient(
                    rgba(0,0,0,0.72),
                    rgba(0,0,0,0.70)
                ),
                url("https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=1800&q=85")
                center/cover;
        }

        .hero-content {
            max-width: 1200px;
            width: 100%;
            margin: auto;
            color: white;
        }

        .tag {
            display: inline-block;

            padding: 8px 14px;
            border-radius: 50px;

            background: rgba(240,90,0,0.15);
            border: 1px solid rgba(240,90,0,0.5);

            color: #ff965c;

            font-size: 13px;
            font-weight: bold;

            margin-bottom: 22px;
        }

        .hero h1 {
            max-width: 800px;

            font-size: clamp(45px, 7vw, 80px);
            line-height: 0.98;

            margin-bottom: 25px;
        }

        .hero h1 span {
            color: var(--laranja);
        }

        .hero p {
            max-width: 650px;

            color: #d5d7da;

            font-size: 18px;
            line-height: 1.7;

            margin-bottom: 30px;
        }

        .hero-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 13px;
        }

        .btn {
            display: inline-block;

            border: 0;
            border-radius: 8px;

            padding: 14px 22px;

            font-weight: bold;

            transition: 0.3s;
        }

        .btn-primary {
            background: var(--laranja);
            color: white;
        }

        .btn-primary:hover {
            background: var(--laranja-escuro);
            transform: translateY(-3px);
        }

        .btn-outline {
            color: white;
            border: 1px solid rgba(255,255,255,0.4);
            background: rgba(255,255,255,0.05);
        }

        .btn-outline:hover {
            background: white;
            color: var(--preto);
        }

        /* =========================================
           VANTAGENS
        ========================================= */

        .advantages {
            background: var(--escuro);
            color: white;
        }

        .advantages-grid {
            max-width: 1200px;
            margin: auto;

            display: grid;
            grid-template-columns: repeat(4, 1fr);
        }

        .advantage {
            padding: 30px 20px;
            border-right: 1px solid rgba(255,255,255,0.08);
        }

        .advantage:last-child {
            border-right: 0;
        }

        .advantage-icon {
            font-size: 28px;
            margin-bottom: 12px;
        }

        .advantage h3 {
            font-size: 16px;
            margin-bottom: 7px;
        }

        .advantage p {
            color: #9ca3af;
            font-size: 13px;
            line-height: 1.5;
        }

        /* =========================================
           SEÇÕES
        ========================================= */

        section {
            padding: 90px 20px;
        }

        .container {
            max-width: 1200px;
            margin: auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 45px;
        }

        .section-header span {
            color: var(--laranja);
            font-size: 13px;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1.5px;
        }

        .section-header h2 {
            font-size: clamp(30px, 5vw, 45px);
            margin-top: 10px;
        }

        .section-header p {
            max-width: 650px;
            margin: 12px auto 0;

            color: var(--cinza);
            line-height: 1.6;
        }

        /* =========================================
           CATEGORIAS
        ========================================= */

        .categories {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
        }

        .category-button {
            border: 1px solid var(--borda);
            background: white;

            padding: 11px 18px;

            border-radius: 50px;

            color: #444;

            transition: 0.3s;
        }

        .category-button:hover,
        .category-button.active {
            background: var(--laranja);
            border-color: var(--laranja);
            color: white;
        }

        /* =========================================
           PRODUTOS
        ========================================= */

        .search-area {
            display: flex;
            gap: 12px;
            margin-bottom: 30px;
        }

        .search-area input,
        .search-area select {
            border: 1px solid var(--borda);
            border-radius: 8px;

            padding: 14px;

            outline: none;
            background: white;
        }

        .search-area input {
            flex: 1;
        }

        .search-area input:focus,
        .search-area select:focus {
            border-color: var(--laranja);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
        }

        .product {
            overflow: hidden;

            background: white;

            border: 1px solid var(--borda);
            border-radius: 14px;

            transition: 0.3s;
        }

        .product:hover {
            transform: translateY(-6px);
            box-shadow: var(--sombra);
        }

        .product-image {
            height: 210px;
            overflow: hidden;
            background: #eee;
        }

        .product-image img {
            width: 100%;
            height: 100%;

            object-fit: cover;

            transition: 0.5s;
        }

        .product:hover img {
            transform: scale(1.07);
        }

        .product-info {
            padding: 18px;
        }

        .product-category {
            color: var(--laranja);

            font-size: 11px;
            font-weight: bold;

            text-transform: uppercase;

            margin-bottom: 7px;
        }

        .product h3 {
            font-size: 17px;
            margin-bottom: 13px;
        }

        .product-bottom {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .price {
            font-size: 14px;
            font-weight: bold;
            color: var(--laranja);
        }

        .add-button {
            border: 0;
            border-radius: 7px;

            background: var(--preto);
            color: white;

            padding: 9px 12px;

            font-weight: bold;
        }

        .add-button:hover {
            background: var(--laranja);
        }

        #noResults {
            display: none;

            text-align: center;

            color: var(--cinza);

            padding: 40px;
        }

        /* =========================================
           SOBRE
        ========================================= */

        .about {
            background: var(--cinza-claro);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .about-image {
            min-height: 430px;

            border-radius: 18px;

            background:
                linear-gradient(
                    rgba(0,0,0,0.2),
                    rgba(0,0,0,0.2)
                ),
                url("https://images.unsplash.com/photo-1541888946425-d81bb19240f5?auto=format&fit=crop&w=1200&q=80")
                center/cover;
        }

        .about-text > span {
            color: var(--laranja);

            font-size: 13px;
            font-weight: bold;

            text-transform: uppercase;
        }

        .about-text h2 {
            font-size: 42px;
            margin: 12px 0 20px;
        }

        .about-text p {
            color: var(--cinza);

            line-height: 1.8;

            margin-bottom: 15px;
        }

        .about-list {
            list-style: none;
            margin-top: 25px;
        }

        .about-list li {
            margin-bottom: 12px;
            font-weight: bold;
        }

        .about-list li::first-letter {
            color: var(--laranja);
        }

        /* =========================================
           CTA
        ========================================= */

        .cta {
            background: var(--laranja);
            color: white;
            text-align: center;
        }

        .cta h2 {
            font-size: clamp(30px, 5vw, 48px);
            margin-bottom: 12px;
        }

        .cta p {
            margin-bottom: 25px;
            opacity: 0.9;
        }

        .cta .btn {
            background: white;
            color: var(--laranja-escuro);
        }

        /* =========================================
           CONTATO
        ========================================= */

        .contact-grid {
            display: grid;
            grid-template-columns: 0.8fr 1.2fr;
            gap: 50px;
        }

        .contact-info h2 {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .contact-info > p {
            color: var(--cinza);
            line-height: 1.7;
            margin-bottom: 25px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 14px;
            margin-bottom: 20px;
        }

        .contact-icon {
            width: 42px;
            height: 42px;

            flex-shrink: 0;

            border-radius: 9px;

            background: #fff1eb;
            color: var(--laranja);

            display: flex;
            align-items: center;
            justify-content: center;
        }

        .contact-item strong {
            display: block;
            margin-bottom: 4px;
        }

        .contact-item span {
            color: var(--cinza);
            font-size: 14px;
        }

        .contact-form {
            background: var(--cinza-claro);
            padding: 30px;
            border-radius: 16px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;

            font-size: 13px;
            font-weight: bold;

            margin-bottom: 7px;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;

            border: 1px solid var(--borda);
            border-radius: 8px;

            padding: 13px;

            outline: none;
            background: white;
        }

        .form-group textarea {
            min-height: 130px;
            resize: vertical;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            border-color: var(--laranja);
        }

        /* =========================================
           FOOTER
        ========================================= */

        footer {
            background: var(--preto);
            color: white;

            padding: 50px 20px 25px;
        }

        .footer-grid {
            max-width: 1200px;
            margin: auto;

            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr;
            gap: 40px;

            padding-bottom: 35px;
        }

        footer h3 {
            margin-bottom: 15px;
        }

        footer p,
        footer a {
            color: #9ca3af;
            font-size: 14px;
            line-height: 1.8;
        }

        footer a:hover {
            color: var(--laranja);
        }

        .footer-bottom {
            max-width: 1200px;
            margin: auto;

            border-top: 1px solid rgba(255,255,255,0.08);

            padding-top: 20px;

            color: #777;
            font-size: 12px;

            display: flex;
            justify-content: space-between;

            gap: 15px;
            flex-wrap: wrap;
        }

        /* =========================================
           WHATSAPP
        ========================================= */

        .whatsapp {
            position: fixed;

            right: 22px;
            bottom: 22px;

            width: 58px;
            height: 58px;

            border-radius: 50%;

            background: var(--verde);
            color: white;

            display: flex;
            align-items: center;
            justify-content: center;

            font-size: 28px;

            z-index: 900;

            box-shadow: 0 8px 25px rgba(0,0,0,0.2);

            animation: pulsar 2s infinite;
        }

        @keyframes pulsar {

            0%,
            100% {
                transform: scale(1);
            }

            50% {
                transform: scale(1.08);
            }
        }

        /* =========================================
           CARRINHO
        ========================================= */

        .cart-overlay {
            position: fixed;
            inset: 0;

            background: rgba(0,0,0,0.55);

            z-index: 2000;

            opacity: 0;
            visibility: hidden;

            transition: 0.3s;
        }

        .cart-overlay.open {
            opacity: 1;
            visibility: visible;
        }

        .cart {
            position: absolute;

            top: 0;
            right: 0;

            width: min(430px, 100%);
            height: 100%;

            background: white;

            display: flex;
            flex-direction: column;

            transform: translateX(100%);

            transition: 0.3s;
        }

        .cart-overlay.open .cart {
            transform: translateX(0);
        }

        .cart-header {
            padding: 20px;

            border-bottom: 1px solid var(--borda);

            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .cart-header h2 {
            font-size: 20px;
        }

        .close-cart {
            border: 0;
            background: transparent;
            font-size: 27px;
        }

        .cart-items {
            flex: 1;

            overflow-y: auto;

            padding: 20px;
        }

        .empty-cart {
            text-align: center;
            color: var(--cinza);

            padding: 50px 10px;
        }

        .empty-cart-icon {
            font-size: 45px;
            margin-bottom: 12px;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;

            gap: 12px;

            border-bottom: 1px solid var(--borda);

            padding: 14px 0;
        }

        .cart-item h4 {
            margin-bottom: 5px;
        }

        .cart-item small {
            color: var(--cinza);
        }

        .remove-item {
            border: 0;
            background: transparent;
            color: #d00000;
            font-size: 12px;
        }

        .cart-footer {
            padding: 20px;
            border-top: 1px solid var(--borda);
        }

        .cart-total {
            display: flex;
            justify-content: space-between;

            font-weight: bold;

            margin-bottom: 15px;
        }

        .send-budget {
            width: 100%;

            border: 0;
            border-radius: 8px;

            padding: 14px;

            background: var(--verde);
            color: white;

            font-weight: bold;
        }

        .send-budget:hover {
            filter: brightness(0.9);
        }

        /* =========================================
           ANIMAÇÃO DE ENTRADA
        ========================================= */

        .fade-up {
            animation: subir 0.8s ease forwards;
        }

        @keyframes subir {
            from {
                opacity: 0;
                transform: translateY(20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* =========================================
           RESPONSIVO
        ========================================= */

        @media (max-width: 950px) {

            nav {
                position: absolute;

                top: 76px;
                left: 0;

                width: 100%;

                background: var(--preto);

                padding: 20px;

                flex-direction: column;
                align-items: flex-start;

                gap: 18px;

                display: none;
            }

            nav.open {
                display: flex;
            }

            .menu-button {
                display: block;
            }

            .advantages-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .advantage:nth-child(2) {
                border-right: 0;
            }

            .products-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .about-grid {
                grid-template-columns: 1fr;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }

            .about-image {
                min-height: 320px;
            }

            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 600px) {

            header {
                height: 68px;
            }

            nav {
                top: 68px;
            }

            .nav {
                padding: 0 15px;
            }

            .logo-icon {
                width: 40px;
                height: 40px;
            }

            .logo-text strong {
                font-size: 14px;
            }

            .logo-text small {
                font-size: 9px;
            }

            .cart-button {
                padding: 9px 10px;
                font-size: 12px;
            }

            .hero {
                min-height: 650px;
                padding-top: 130px;
            }

            .hero p {
                font-size: 15px;
            }

            section {
                padding: 65px 15px;
            }

            .advantages-grid {
                grid-template-columns: 1fr 1fr;
            }

            .advantage {
                padding: 22px 12px;
            }

            .products-grid {
                grid-template-columns: 1fr;
            }

            .search-area {
                flex-direction: column;
            }

            .about-text h2,
            .contact-info h2 {
                font-size: 32px;
            }

            .footer-grid {
                grid-template-columns: 1fr;
            }

            .footer-bottom {
                flex-direction: column;
            }

            .whatsapp {
                width: 52px;
                height: 52px;

                right: 15px;
                bottom: 15px;
            }
        }

    </style>
</head>

<body>

    <!-- =========================================
         TELA DE CARREGAMENTO
    ========================================= -->

    <div id="loading">

        <div class="loader"></div>

        <div class="loader-title">
            G Lopes Construções
        </div>

        <div class="loader-subtitle">
            Ipu - Ceará
        </div>

    </div>


    <!-- =========================================
         CABEÇALHO
    ========================================= -->

    <header>

        <div class="nav">

            <a href="#inicio" class="logo">

                <div class="logo-icon">
                    GL
                </div>

                <div class="logo-text">

                    <strong>
                        G Lopes Construções
                    </strong>

                    <small>
                        Ipu - Ceará
                    </small>

                </div>

            </a>


            <nav id="navMenu">

                <a href="#inicio">
                    Início
                </a>

                <a href="#categorias">
                    Categorias
                </a>

                <a href="#produtos">
                    Produtos
                </a>

                <a href="#sobre">
                    Sobre
                </a>

                <a href="#contato">
                    Contato
                </a>

            </nav>


            <div class="nav-actions">

                <button
                    class="cart-button"
                    id="openCart"
                >
                    🛒 Orçamento
                    <span id="cartCount">0</span>
                </button>

                <button
                    class="menu-button"
                    id="menuButton"
                >
                    ☰
                </button>

            </div>

        </div>

    </header>


    <!-- =========================================
         CONTEÚDO
    ========================================= -->

    <main>

        <!-- HERO -->

        <section
            class="hero"
            id="inicio"
        >

            <div class="hero-content fade-up">

                <span class="tag">
                    📍 IPU - CEARÁ
                </span>

                <h1>
                    Tudo para sua
                    <span>obra.</span>
                </h1>

                <p>
                    Materiais para construção, reforma e acabamento.
                    Encontre os produtos que você precisa para
                    transformar seu projeto em realidade.
                </p>

                <div class="hero-buttons">

                    <a
                        href="#produtos"
                        class="btn btn-primary"
                    >
                        Ver produtos
                    </a>

                    <a
                        href="#contato"
                        class="btn btn-outline"
                    >
                        Falar conosco
                    </a>

                </div>

            </div>

        </section>


        <!-- VANTAGENS -->

        <section class="advantages">

            <div class="advantages-grid">

                <div class="advantage">

                    <div class="advantage-icon">
                        🏗️
                    </div>

                    <h3>
                        Variedade
                    </h3>

                    <p>
                        Produtos para diferentes
                        etapas da sua obra.
                    </p>

                </div>


                <div class="advantage">

                    <div class="advantage-icon">
                        🤝
                    </div>

                    <h3>
                        Atendimento
                    </h3>

                    <p>
                        Atendimento para ajudar você
                        a encontrar o que precisa.
                    </p>

                </div>


                <div class="advantage">

                    <div class="advantage-icon">
                        💰
                    </div>

                    <h3>
                        Orçamento
                    </h3>

                    <p>
                        Monte sua lista e solicite
                        seu orçamento.
                    </p>

                </div>


                <div class="advantage">

                    <div class="advantage-icon">
                        📍
                    </div>

                    <h3>
                        Ipu - CE
                    </h3>

                    <p>
                        Atendendo clientes de Ipu
                        e região.
                    </p>

                </div>

            </div>

        </section>


        <!-- =========================================
             CATEGORIAS
        ========================================= -->

        <section id="categorias">

            <div class="container">

                <div class="section-header">

                    <span>
                        Encontre rapidamente
                    </span>

                    <h2>
                        Categorias
                    </h2>

                    <p>
                        Escolha uma categoria para
                        encontrar os produtos que procura.
                    </p>

                </div>


                <div class="categories">

                    <button
                        class="category-button active"
                        data-category="todos"
                    >
                        Todos
                    </button>

                    <button
                        class="category-button"
                        data-category="agregados"
                    >
                        Agregados
                    </button>

                    <button
                        class="category-button"
                        data-category="alvenaria"
                    >
                        Alvenaria
                    </button>

                    <button
                        class="category-button"
                        data-category="ferragens"
                    >
                        Ferragens
                    </button>

                    <button
                        class="category-button"
                        data-category="tintas"
                    >
                        Tintas
                    </button>

                    <button
                        class="category-button"
                        data-category="eletrica"
                    >
                        Elétrica
                    </button>

                    <button
                        class="category-button"
                        data-category="hidraulica"
                    >
                        Hidráulica
                    </button>

                </div>

            </div>

        </section>


        <!-- =========================================
             PRODUTOS
        ========================================= -->

        <section
            id="produtos"
            style="padding-top:20px;"
        >

            <div class="container">

                <div class="section-header">

                    <span>
                        Catálogo
                    </span>

                    <h2>
                        Nossos produtos
                    </h2>

                    <p>
                        Adicione os produtos que deseja
                        consultar em seu orçamento.
                    </p>

                </div>


                <div class="search-area">

                    <input
                        type="search"
                        id="search"
                        placeholder="🔎 Buscar produto..."
                    >


                    <select id="filter">

                        <option value="todos">
                            Todas as categorias
                        </option>

                        <option value="agregados">
                            Agregados
                        </option>

                        <option value="alvenaria">
                            Alvenaria
                        </option>

                        <option value="ferragens">
                            Ferragens
                        </option>

                        <option value="tintas">
                            Tintas
                        </option>

                        <option value="eletrica">
                            Elétrica
                        </option>

                        <option value="hidraulica">
                            Hidráulica
                        </option>

                    </select>

                </div>


                <div
                    class="products-grid"
                    id="productsGrid"
                ></div>


                <div id="noResults">
                    Nenhum produto encontrado.
                </div>

            </div>

        </section>


        <!-- =========================================
             SOBRE
        ========================================= -->

        <section
            class="about"
            id="sobre"
        >

            <div class="container about-grid">

                <div class="about-image"></div>


                <div class="about-text">

                    <span>
                        Sobre a loja
                    </span>

                    <h2>
                        G Lopes Construções
                    </h2>

                    <p>
                        A G Lopes Construções é uma loja
                        voltada para materiais de construção
                        em Ipu, Ceará.
                    </p>

                    <p>
                        Aqui você encontra produtos para
                        construção, reforma, manutenção,
                        acabamento, instalações elétricas
                        e hidráulicas.
                    </p>

                    <ul class="about-list">

                        <li>
                            ✓ Materiais para construção
                        </li>

                        <li>
                            ✓ Ferragens
                        </li>

                        <li>
                            ✓ Tintas e acabamentos
                        </li>

                        <li>
                            ✓ Produtos elétricos
                        </li>

                        <li>
                            ✓ Produtos hidráulicos
                        </li>

                    </ul>

                </div>

            </div>

        </section>


        <!-- =========================================
             CTA
        ========================================= -->

        <section class="cta">

            <div class="container">

                <h2>
                    Precisa de materiais para sua obra?
                </h2>

                <p>
                    Monte sua lista de produtos
                    e solicite um orçamento.
                </p>

                <button
                    class="btn"
                    id="ctaCart"
                >
                    🛒 Montar orçamento
                </button>

            </div>

        </section>


        <!-- =========================================
             CONTATO
        ========================================= -->

        <section id="contato">

            <div class="container contact-grid">


                <div class="contact-info">

                    <h2>
                        Entre em contato
                    </h2>

                    <p>
                        Fale com a G Lopes Construções
                        para tirar dúvidas, solicitar
                        informações ou pedir um orçamento.
                    </p>


                    <div class="contact-item">

                        <div class="contact-icon">
                            📍
                        </div>

                        <div>

                            <strong>
                                Localização
                            </strong>

                            <span>
                                Ipu - Ceará
                            </span>

                        </div>

                    </div>


                    <div class="contact-item">

                        <div class="contact-icon">
                            📱
                        </div>

                        <div>

                            <strong>
                                WhatsApp
                            </strong>

                            <span>
                                (88) 9691-3333
                            </span>

                        </div>

                    </div>


                    <div class="contact-item">

                        <div class="contact-icon">
                            🏗️
                        </div>

                        <div>

                            <strong>
                                Atendimento
                            </strong>

                            <span>
                                Materiais para sua construção
                            </span>

                        </div>

                    </div>

                </div>


                <!-- FORMULÁRIO -->

                <form
                    class="contact-form"
                    id="contactForm"
                >

                    <div class="form-group">

                        <label for="name">
                            Nome
                        </label>

                        <input
                            type="text"
                            id="name"
                            placeholder="Digite seu nome"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label for="phone">
                            Telefone
                        </label>

                        <input
                            type="tel"
                            id="phone"
                            placeholder="(88) 9691-3333"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label for="message">
                            Mensagem
                        </label>

                        <textarea
                            id="message"
                            placeholder="Como podemos ajudar?"
                            required
                        ></textarea>

                    </div>


                    <button
                        class="btn btn-primary"
                        type="submit"
                    >
                        📱 Enviar pelo WhatsApp
                    </button>

                </form>

            </div>

        </section>

    </main>


    <!-- =========================================
         FOOTER
    ========================================= -->

    <footer>

        <div class="footer-grid">

            <div>

                <h3>
                    G Lopes Construções
                </h3>

                <p>
                    Materiais para construção,
                    reforma e acabamento.
                </p>

            </div>


            <div>

                <h3>
                    Links
                </h3>

                <p>
                    <a href="#inicio">
                        Início
                    </a>
                </p>

                <p>
                    <a href="#categorias">
                        Categorias
                    </a>
                </p>

                <p>
                    <a href="#produtos">
                        Produtos
                    </a>
                </p>

                <p>
                    <a href="#contato">
                        Contato
                    </a>
                </p>

            </div>


            <div>

                <h3>
                    Contato
                </h3>

                <p>
                    📍 Ipu - Ceará
                </p>

                <p>
                    📱 (88) 9691-3333
                </p>

                <p>
                    💬 WhatsApp
                </p>

            </div>

        </div>


        <div class="footer-bottom">

            <span>
                © <span id="year"></span>
                G Lopes Construções.
                Todos os direitos reservados.
            </span>

            <span>
                Ipu - Ceará
            </span>

        </div>

    </footer>


    <!-- =========================================
         BOTÃO WHATSAPP
    ========================================= -->

    <a
        href="#"
        class="whatsapp"
        id="whatsapp"
        aria-label="Falar pelo WhatsApp"
    >
        💬
    </a>


    <!-- =========================================
         CARRINHO / ORÇAMENTO
    ========================================= -->

    <div
        class="cart-overlay"
        id="cartOverlay"
    >

        <aside class="cart">

            <div class="cart-header">

                <h2>
                    Meu orçamento
                </h2>

                <button
                    class="close-cart"
                    id="closeCart"
                >
                    ×
                </button>

            </div>


            <div
                class="cart-items"
                id="cartItems"
            ></div>


            <div class="cart-footer">

                <div class="cart-total">

                    <span>
                        Total:
                    </span>

                    <span id="total">
                        Consultar
                    </span>

                </div>


                <button
                    class="send-budget"
                    id="sendBudget"
                >
                    📱 Enviar orçamento pelo WhatsApp
                </button>

            </div>

        </aside>

    </div>


    <!-- =========================================
         JAVASCRIPT
    ========================================= -->

    <script>

        /* =========================================
           CONFIGURAÇÃO DA LOJA
        ========================================= */

        const loja = {

            nome: "G Lopes Construções",

            cidade: "Ipu - CE",

            whatsapp: "558896913333"

        };


        /* =========================================
           PRODUTOS
        ========================================= */

        const produtos = [

            {
                id: 1,
                nome: "Cimento",
                categoria: "agregados",
                imagem: "https://www.lojascoqueiro.com.br/anexo/imagem-destaque?imagem=17260"
            },

            {
                id: 2,
                nome: "Areia",
                categoria: "agregados",
                imagem:"https://construindocasas.com.br/wp-content/uploads/2021/04/Areia-min-1024x576.jpg"
            },

            {
                id: 3,
                nome: "Brita",
                categoria: "agregados",
                imagem: "https://rudnickminerios.com.br/site/uploads/2024/04/38-brita-1-min-scaled.webp"
            },
   
            {
                id: 4,
                nome: "Tijolo",
                categoria: "alvenaria",
                imagem: "https://lojaopara.sfo2.cdn.digitaloceanspaces.com/products/28/1ddb6c189f49f07e80c513aa6ad969da.png"
            },

        {
                id: 5,
                nome: "Ferramentas de construção",
                categoria: "Ferragens",
                imagem: "https://www.segmaxepi.com.br/imagens/thumbs/equipamentos-de-construcao-civil.jpg"
            },

            {
                id: 6,
                nome: "Vergalhão",
                categoria: "ferragens",
                imagem: "https://www.ferroeacorossetti.com.br/wp-content/uploads/2018/12/ca-60.png"
            },

            {
                id: 7,
                nome: "Arame recozido",
                categoria: "ferragens",
                imagem: "https://metalwire.com.br/wp-content/uploads/2023/04/arame-atc-estocador-metalwire-300x300.png"
            },

            {
                id: 8,
                nome: "Tinta para parede",
                categoria: "tintas",
                imagem: "https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjIcmoKw0UL_St4HhDC5ODWGkw4lbn8YnXCb3SLYqOrYl2Qbb1Uc3-vT0uCHTO1AJfRZvrvmyHPJhyphenhyphen_q20C2DjiAY2DLaIA8YCLjlzdm2U3h4MMZLZSG9MCbm56QdMYhlYkrRfT_OMJQVKKm6pPOKR7yH1Xv02OVH9lW0zs7peKb-J_PG1emlg4/s395/coral%2011.png"
            },

            {
                id: 9,
                nome: "Massa corrida",
                categoria: "tintas",
                imagem: "https://images.tcdn.com.br/img/img_prod/1312160/massa_corrida_branco_25kg_coral_2291_1_17efd7aa4be2b164c5f1c45ed94f46c2.jpg"
            },

            {
                id: 10,
                nome: "Lâmpada LED",
                categoria: "eletrica",
                imagem: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ76YyDv4YuzL94DcvcIkNf-XwmPVXqiW1p8uhxNswNeTKdla1Oebw9MMU&s=10"
            },

            {
                id: 11,
                nome: "Tomada",
                categoria: "eletrica",
                imagem: "https://normatel.fbitsstatic.net/img/p/conjunto-tomada-dupla-10a-4x2-canoa-romazi-89449/276653.jpg?w=770&h=770&v=202504160846"     },

            {
                id: 12,
                nome: "Tubo PVC",
                categoria: "hidraulica",
                imagem: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSB_ISdEJpBnX263SWNdP8G4JB79Zc0Q6bbfQE7FHY7KGc1b7YDQWj-F6g&s=10"
            }

        ];


        /* =========================================
           VARIÁVEIS
        ========================================= */

        let carrinho = [];

        let categoriaAtual = "todos";


        /* =========================================
           NOME DA CATEGORIA
        ========================================= */

        function nomeCategoria(categoria) {

            const nomes = {

                agregados: "Agregados",

                alvenaria: "Alvenaria",

                ferragens: "Ferragens",

                tintas: "Tintas",

                eletrica: "Elétrica",

                hidraulica: "Hidráulica"

            };

            return nomes[categoria] || categoria;

        }


        /* =========================================
           MOSTRAR PRODUTOS
        ========================================= */

        function mostrarProdutos() {

            const grid =
                document.getElementById("productsGrid");

            const busca =
                document
                    .getElementById("search")
                    .value
                    .toLowerCase()
                    .trim();

            const filtro =
                document.getElementById("filter").value;


            const lista = produtos.filter(produto => {

                const categoriaOK =
                    categoriaAtual === "todos" ||
                    produto.categoria === categoriaAtual;

                const filtroOK =
                    filtro === "todos" ||
                    produto.categoria === filtro;

                const buscaOK =
                    produto.nome
                        .toLowerCase()
                        .includes(busca);

                return categoriaOK && filtroOK && buscaOK;

            });


            grid.innerHTML = "";


            document.getElementById("noResults").style.display =
                lista.length === 0
                    ? "block"
                    : "none";


            lista.forEach(produto => {

                const card =
                    document.createElement("article");

                card.className = "product";


                card.innerHTML = `

                    <div class="product-image">

                        <img
                            src="${produto.imagem}"
                            alt="${produto.nome}"
                            loading="lazy"
                        >

                    </div>

                    <div class="product-info">

                        <div class="product-category">
                            ${nomeCategoria(produto.categoria)}
                        </div>

                        <h3>
                            ${produto.nome}
                        </h3>

                        <div class="product-bottom">

                            <span class="price">
                                Consulte o preço
                            </span>

                            <button
                                class="add-button"
                                onclick="adicionar(${produto.id})"
                            >
                                + Adicionar
                            </button>

                        </div>

                    </div>

                `;


                grid.appendChild(card);

            });

        }


        /* =========================================
           ADICIONAR AO ORÇAMENTO
        ========================================= */

        function adicionar(id) {

            const existente =
                carrinho.find(item => item.id === id);


            if (existente) {

                existente.quantidade++;

            } else {

                carrinho.push({

                    id: id,

                    quantidade: 1

                });

            }


            atualizarCarrinho();

            abrirCarrinho();

        }


        /* =========================================
           REMOVER
        ========================================= */

        function remover(id) {

            carrinho =
                carrinho.filter(
                    item => item.id !== id
                );

            atualizarCarrinho();

        }


        /* =========================================
           ATUALIZAR CARRINHO
        ========================================= */

        function atualizarCarrinho() {

            const container =
                document.getElementById("cartItems");

            const contador =
                document.getElementById("cartCount");


            const quantidade =
                carrinho.reduce(
                    (total, item) =>
                        total + item.quantidade,
                    0
                );


            contador.textContent = quantidade;


            if (carrinho.length === 0) {

                container.innerHTML = `

                    <div class="empty-cart">

                        <div class="empty-cart-icon">
                            🛒
                        </div>

                        <p>
                            Seu orçamento está vazio.
                        </p>

                        <small>
                            Adicione produtos ao orçamento.
                        </small>

                    </div>

                `;

                return;

            }


            container.innerHTML = "";


            carrinho.forEach(item => {

                const produto =
                    produtos.find(
                        produto => produto.id === item.id
                    );


                const div =
                    document.createElement("div");

                div.className = "cart-item";


                div.innerHTML = `

                    <div>

                        <h4>
                            ${produto.nome}
                        </h4>

                        <small>
                            Quantidade:
                            ${item.quantidade}
                        </small>

                    </div>

                    <button
                        class="remove-item"
                        onclick="remover(${produto.id})"
                    >
                        Remover
                    </button>

                `;


                container.appendChild(div);

            });

        }


        /* =========================================
           ABRIR CARRINHO
        ========================================= */

        function abrirCarrinho() {

            document
                .getElementById("cartOverlay")
                .classList.add("open");

        }


        /* =========================================
           FECHAR CARRINHO
        ========================================= */

        function fecharCarrinho() {

            document
                .getElementById("cartOverlay")
                .classList.remove("open");

        }


        /* =========================================
           BOTÃO DO CARRINHO
        ========================================= */

        document
            .getElementById("openCart")
            .addEventListener(
                "click",
                abrirCarrinho
            );


        document
            .getElementById("ctaCart")
            .addEventListener(
                "click",
                abrirCarrinho
            );


        document
            .getElementById("closeCart")
            .addEventListener(
                "click",
                fecharCarrinho
            );


        /* =========================================
           FECHAR CARRINHO CLICANDO FORA
        ========================================= */

        document
            .getElementById("cartOverlay")
            .addEventListener(
                "click",
                function(event) {

                    if (
                        event.target ===
                        document.getElementById("cartOverlay")
                    ) {

                        fecharCarrinho();

                    }

                }
            );


        /* =========================================
           ENVIAR ORÇAMENTO
        ========================================= */

        document
            .getElementById("sendBudget")
            .addEventListener(
                "click",
                function() {

                    if (carrinho.length === 0) {

                        alert(
                            "Adicione pelo menos um produto ao orçamento."
                        );

                        return;

                    }


                    let mensagem =
                        "Olá! Gostaria de solicitar um orçamento na G Lopes Construções.%0A%0A";


                    mensagem +=
                        "Produtos:%0A";


                    carrinho.forEach(item => {

                        const produto =
                            produtos.find(
                                p => p.id === item.id
                            );


                        mensagem +=
                            `• ${produto.nome} - Quantidade: ${item.quantidade}%0A`;

                    });


                    mensagem +=
                        `%0ALocalização: ${loja.cidade}`;


                    window.open(

                        `https://wa.me/${loja.whatsapp}?text=${mensagem}`,

                        "_blank"

                    );

                }
            );


        /* =========================================
           BUSCA
        ========================================= */

        document
            .getElementById("search")
            .addEventListener(
                "input",
                mostrarProdutos
            );


        /* =========================================
           FILTRO
        ========================================= */

        document
            .getElementById("filter")
            .addEventListener(
                "change",
                function() {

                    categoriaAtual = this.value;


                    document
                        .querySelectorAll(".category-button")
                        .forEach(button => {

                            button.classList.toggle(

                                "active",

                                button.dataset.category ===
                                categoriaAtual

                            );

                        });


                    mostrarProdutos();

                }
            );


        /* =========================================
           BOTÕES DE CATEGORIA
        ========================================= */

        document
            .querySelectorAll(".category-button")
            .forEach(button => {

                button.addEventListener(
                    "click",
                    function() {

                        categoriaAtual =
                            this.dataset.category;


                        document
                            .querySelectorAll(".category-button")
                            .forEach(btn => {

                                btn.classList.remove(
                                    "active"
                                );

                            });


                        this.classList.add("active");


                        document.getElementById(
                            "filter"
                        ).value = categoriaAtual;


                        mostrarProdutos();

                    }
                );

            });


        /* =========================================
           FORMULÁRIO DE CONTATO
        ========================================= */

        document
            .getElementById("contactForm")
            .addEventListener(
                "submit",
                function(event) {

                    event.preventDefault();


                    const nome =
                        document
                            .getElementById("name")
                            .value;


                    const telefone =
                        document
                            .getElementById("phone")
                            .value;


                    const mensagem =
                        document
                            .getElementById("message")
                            .value;


                    const texto =

                        `Olá! Meu nome é ${nome}.%0A%0A` +

                        `Telefone: ${telefone}%0A%0A` +

                        `Mensagem: ${mensagem}`;


                    window.open(

                        `https://wa.me/${loja.whatsapp}?text=${texto}`,

                        "_blank"

                    );

                }
            );


        /* =========================================
           BOTÃO WHATSAPP
        ========================================= */

        document
            .getElementById("whatsapp")
            .addEventListener(
                "click",
                function(event) {

                    event.preventDefault();


                    const mensagem =
                        encodeURIComponent(
                            "Olá! Gostaria de falar com a G Lopes Construções."
                        );


                    window.open(

                        `https://wa.me/${loja.whatsapp}?text=${mensagem}`,

                        "_blank"

                    );

                }
            );


        /* =========================================
           MENU MOBILE
        ========================================= */

        document
            .getElementById("menuButton")
            .addEventListener(
                "click",
                function() {

                    document
                        .getElementById("navMenu")
                        .classList.toggle("open");

                }
            );


        /* =========================================
           FECHAR MENU MOBILE
        ========================================= */

        document
            .querySelectorAll("nav a")
            .forEach(link => {

                link.addEventListener(
                    "click",
                    function() {

                        document
                            .getElementById("navMenu")
                            .classList.remove("open");

                    }
                );

            });


        /* =========================================
           ANO AUTOMÁTICO
        ========================================= */

        document
            .getElementById("year")
            .textContent =
            new Date().getFullYear();


        /* =========================================
           INICIAR PRODUTOS
        ========================================= */

        mostrarProdutos();

        atualizarCarrinho();


        /* =========================================
           FINALIZAR LOADING
        ========================================= */

        window.addEventListener(
            "load",
            function() {

                setTimeout(
                    function() {

                        document
                            .getElementById("loading")
                            .classList.add("hidden");

                    },
                    900
                );

            }
        );

    </script>

</body>
</html>
```
