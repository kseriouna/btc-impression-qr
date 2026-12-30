
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="referrer" content="no-referrer">
<title>BTC - Impression QR</title>

<style>
    body {
        font-family: Arial, sans-serif;
        background: white;
        text-align: center;
        margin: 0;
        padding: 20px;
    }

    .etiquette {
        width: 100%;
        max-width: 180mm;
        margin: auto;
        padding: 15px;
        box-sizing: border-box;
    }

    h1 {
        color: #203B53;
        font-size: 26px;
        margin: 0 0 20px;
    }

    #qr {
        width: 160px;
        height: 160px;
        object-fit: contain;
        margin-bottom: 20px;
    }

    #client {
        font-size: 20px;
        font-weight: bold;
        color: #485460;
        margin-bottom: 25px;
    }

    #date {
        font-size: 18px;
        margin-bottom: 20px;
    }

    #reception {
        font-size: 22px;
        font-weight: bold;
        color: #203B53;
    }

    button {
        background: #203B53;
        color: white;
        padding: 15px 40px;
        font-size: 22px;
        border: none;
        border-radius: 8px;
        margin-top: 30px;
    }

    @page {
        size: A4 portrait;
        margin: 10mm;
    }

    @media print {
        button {
            display: none;
        }

        body {
            padding: 0;
        }

        .etiquette {
            break-inside: avoid;
        }
    }
</style>
</head>

<body>

<div class="etiquette">

    <h1>BT CONTROLES</h1>

    <img id="qr"
         alt="QR code de test"
         src="https://quickchart.io/qr?size=350&format=png&text=TEST">

    <div id="client">Client : TEST</div>

    <div id="date">30/12/2026</div>

    <div id="reception">
        Réception n° : TEST-001
    </div>

</div>

<button onclick="window.print()">
    IMPRIMER
</button>

<script>
    window.addEventListener("load", function() {
        setTimeout(function() {
            window.print();
        }, 1000);
    });
</script>

</body>
</html>

