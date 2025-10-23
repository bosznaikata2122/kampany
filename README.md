<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hivatalos Kampányoldal</title>
    <style>
        /* Alapvető Stílusok */
        body {
            display: flex;
            flex-direction: column; /* Tartalom elrendezése fentről lefelé */
            min-height: 100vh;
            margin: 0;
            background-color: #f7f7f7; /* Világosabb, semleges háttér */
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #333;
        }

        /* Fejléc (Header) */
        header {
            background-color: #34495e; /* Sötétkék/szürke fejléc */
            color: white;
            padding: 15px 30px;
            text-align: left;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }
        header h1 {
            margin: 0;
            font-size: 1.8em;
        }

        /* Fő Tartalom Konténer */
        main {
            flex-grow: 1; /* A fő tartalom kitölti a rendelkezésre álló helyet */
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        /* A Középső Kör (Most egy akció gomb/CTA) Stílusa */
        #clickCircle {
            width: 250px;
            height: 250px;
            background-color: #e74c3c; /* Piros, figyelemfelkeltő szín */
            color: white;
            border-radius: 50%; /* Kör alak */
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            font-size: 1.8em;
            font-weight: bold;
            cursor: pointer;
            text-align: center;
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.3); /* Erősebb árnyék */
            transition: all 0.3s ease; /* Finom átmenet */
        }

        #clickCircle span {
            font-size: 0.6em;
            margin-top: 5px;
            font-weight: normal;
        }

        /* Hover effektus */
        #clickCircle:hover {
            background-color: #c0392b; /* Sötétebb piros hoverre */
            transform: scale(1.05) rotate(-1deg);
        }

        /* Eredmény Üzenet Stílusa */
        #messageContainer {
            text-align: center;
            max-width: 80%;
            padding: 30px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            display: none; /* Alapból elrejtve */
        }
        #campaignMessage {
            font-size: 3em;
            font-weight: 900;
            color: #2c3e50; /* Sötét szöveg */
            line-height: 1.2;
        }
        #campaignMessage span {
            color: #e74c3c; /* A név/osztály kiemelése */
        }

        /* Lábléc (Footer) */
        footer {
            background-color: #bdc3c7; /* Szürke lábléc */
            color: #333;
            padding: 10px;
            text-align: center;
            font-size: 0.85em;
        }

    </style>
</head>
<body>

    <header>
        <h1>A Kampány</h1>
    </header>

    <main>
        <div id="clickCircle">
            KATTINTS RÁ!
            <span>Tudj meg többet!</span>
        </div>

        <div id="messageContainer">
            <p id="campaignMessage">
                Szavazzatok <span>Molnár Adrira</span> 13.A! 🎉
            </p>
        </div>
    </main>

    <footer>
        <p>&copy; 2025. Molnár Adri Kampánycsapata. Minden jog fenntartva.</p>
    </footer>

    <script>
        document.getElementById('clickCircle').addEventListener('click', function() {
            // 1. Elrejtjük a kört
            this.style.display = 'none';

            // 2. Megkeressük az üzenet konténert
            const messageContainer = document.getElementById('messageContainer');

            // 3. Megjelenítjük az üzenet konténert
            messageContainer.style.display = 'block';

            // 4. Eltávolítjuk a vibrációs osztályt (ami már nincs is benne, de jó a tisztaság kedvéért)
            // A felirat most statikus, letisztult stílussal jelenik meg.
        });
    </script>

</body>
</html>
