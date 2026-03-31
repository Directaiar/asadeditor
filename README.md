# asadeditor
Im a editor i edit vdeos for low prices with high quality 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>editor Asad</title>
    <style>
        :root {
            --bg-color: #121212;
            --text-color: #ffffff;
            --accent-color: #00e5ff;
            --card-bg: #1e1e1e;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            scroll-behavior: smooth;
        }

        header {
            background-color: var(--card-bg);
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--accent-color);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        header h1 {
            margin: 0;
            font-size: 1.8rem;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        header h1 span {
            color: var(--accent-color);
        }

        nav a {
            color: var(--text-color);
            text-decoration: none;
            margin-left: 20px;
            font-weight: bold;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent-color);
        }

        section {
            padding: 5rem 5%;
            text-align: center;
        }

        h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--accent-color);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .subtitle {
            color: #aaaaaa;
            margin-bottom: 3rem;
            font-size: 1.1rem;
        }

        /* Portfolio Section */
        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-top: 2rem;
        }

        .grid-item {
            background-color: var(--card-bg);
            padding: 15px;
            border-radius: 12px;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        .grid-item:hover {
            transform: translateY(-8px);
            box-shadow: 0 10px 20px rgba(0, 229, 255, 0.15);
        }

        .grid-item img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            border-radius: 8px;
            border: 1px solid #333;
        }

        .grid-item h4 {
            margin: 15px 0 5px 0;
            color: var(--accent-color);
            font-size: 1.2rem;
        }

        .grid-item p {
            margin: 0;
            font-size: 0.9rem;
            color: #ccc;
        }

        /* Pricing Section */
        .pricing-card {
            background-color: var(--card-bg);
            border: 2px solid var(--accent-color);
            border-radius: 15px;
            padding: 3rem 2rem;
            max-width: 450px;
            margin: 0 auto;
            box-shadow: 0 4px 25px rgba(0, 229, 255, 0.1);
            position: relative;
            overflow: hidden;
        }

        .pricing-card h3 {
            font-size: 2rem;
            margin: 0;
        }

        .pricing-card .price {
            font-size: 3rem;
            color: var(--accent-color);
            margin: 1.5rem 0;
            font-weight: bold;
        }

        .pricing-card .price span {
            font-size: 1rem;
            color: #aaa;
        }

        .features-list {
            text-align: left;
            margin-top: 25px;
            line-height: 2.2;
            list-style-type: none;
            padding: 0;
        }

        .features-list li {
            border-bottom: 1px solid #333;
            padding-bottom: 5px;
        }

        .features-list li::before {
            content: "✓ ";
            color: var(--accent-color);
            font-weight: bold;
        }

        /* Contact Section */
        .contact-info {
            background-color: var(--card-bg);
            max-width: 600px;
            margin: 0 auto;
            padding: 2.5rem;
            border-radius: 15px;
            font-size: 1.2rem;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        .contact-info p {
            margin: 20px 0;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }

        .contact-info strong {
            color: var(--accent-color);
            min-width: 120px;
            text-align: right;
        }

        .input-placeholder {
            background: #121212;
            padding: 10px 20px;
            border-radius: 5px;
            border: 1px solid #333;
            color: #fff;
            flex-grow: 1;
            text-align: left;
        }

        footer {
            text-align: center;
            padding: 2rem;
            background-color: var(--card-bg);
            border-top: 1px solid #333;
            color: #888;
        }
    </style>
</head>
<body>

    <header>
        <h1>editor <span>Asad</span></h1>
        <nav>
            <a href="#portfolio">Portfolio</a>
            <a href="#pricing">Pricing</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section id="portfolio">
        <h2>Featured Edits</h2>
        <p class="subtitle">High-retention Shorts, cinematic montages, and heavy-hitting transitions.</p>
        
        <div class="grid-container">
            <div class="grid-item">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/11218650372098612607_0" alt="Gaming Setup">
                <h4>Gaming Montages</h4>
                <p>Fast-paced cuts for GTA and Free Fire gameplay.</p>
            </div>
            
            <div class="grid-item">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/11218650372098612607_1" alt="Anime Editing">
                <h4>Anime AMVs</h4>
                <p>Heavy sync, impacts, and flow edits featuring Goku and more.</p>
            </div>
            
            <div class="grid-item">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/11218650372098612607_2" alt="Automotive Edits">
                <h4>Automotive & Trends</h4>
                <p>Cinematic styling and speed-ramping for BMWs and car culture.</p>
            </div>
            
            <div class="grid-item">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/11218650372098612607_3" alt="Shorts Timeline">
                <h4>Viral Shorts</h4>
                <p>Optimized 9:16 vertical edits designed to maximize viewer retention.</p>
            </div>
        </div>
    </section>

    <section id="pricing">
        <h2>Editing Rates</h2>
        <p class="subtitle">Professional quality without breaking the bank.</p>
        
        <div class="pricing-card">
            <h3>Standard Video</h3>
            <div class="price">&lt; 1000 <span>PKR</span></div>
            <p style="color: #ccc; margin-bottom: 20px;">Up to 3 minutes of fully polished video.</p>
            
            <ul class="features-list">
                <li>Dynamic Transitions & Effects</li>
                <li>Beat-synced Audio</li>
                <li>Color Correction</li>
                <li>Text & Captions (Shorts)</li>
                <li>Fast Turnaround Time</li>
            </ul>
        </div>
    </section>

    <section id="contact">
        <h2>Get In Touch</h2>
        <p class="subtitle">Drop me a message to start your next video project.</p>
        
        <div class="contact-info">
            <p>
                <strong>WhatsApp:</strong> 
                <span class="input-placeholder">+92 [Your Number]</span>
            </p>
            <p>
                <strong>Email:</strong> 
                <span class="input-placeholder">[Your Email]@gmail.com</span>
            </p>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Editor Asad. Let's create something viral.</p>
    </footer>

</body>
</html>
