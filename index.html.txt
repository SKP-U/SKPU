<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sakhyaputra Campus | Study in Thailand</title>
    <style>
        :root {
            --primary-blue: #1a2a6c;
            --gold-accent: #f1c40f;
            --text-dark: #2c3e50;
            --bg-light: #f9f9f9;
        }

        body {
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--bg-light);
            color: var(--text-dark);
        }

        /* Navigation & Header */
        header {
            background: var(--primary-blue);
            color: white;
            padding: 60px 20px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 3rem;
            letter-spacing: 2px;
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .container {
            max-width: 1100px;
            margin: -40px auto 40px auto;
            padding: 20px;
        }

        /* Hero Section */
        .hero-box {
            background: white;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            text-align: center;
        }

        .price-hero {
            font-size: 48px;
            color: var(--primary-blue);
            font-weight: bold;
            margin: 10px 0;
        }

        /* Information Cards */
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border-top: 4px solid var(--gold-accent);
        }

        .card h3 {
            color: var(--primary-blue);
            margin-top: 0;
        }

        /* Call to Action Button */
        .cta-button {
            display: inline-block;
            background: var(--gold-accent);
            color: #000;
            padding: 18px 45px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            font-size: 1.1rem;
            margin-top: 25px;
            transition: all 0.3s ease;
            text-transform: uppercase;
        }

        .cta-button:hover {
            background: #d4ac0d;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .badge {
            background: #e74c3c;
            color: white;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            display: inline-block;
            margin-bottom: 10px;
        }

        footer {
            text-align: center;
            padding: 40px;
            background: #eee;
            margin-top: 50px;
        }
    </style>
</head>
<body>

<header>
    <h1>SAKHYAPUTRA CAMPUS</h1>
    <p>Your Gateway to Excellence in Thailand</p>
</header>

<div class="container">
    <div class="hero-box">
        <span class="badge">Limited Slots Available</span>
        <h2>Global Admissions Open</h2>
        <p>Apply now to join our diverse international community with the most affordable scholarship program in Southeast Asia.</p>
        <div class="price-hero">$5.00</div>
        <p><strong>Initial Application Fee Only</strong></p>
        <a href="#" class="cta-button">Apply Now</a>
    </div>

    <div class="info-grid">
        <div class="card">
            <h3>Free Accommodation</h3>
            <p>Focus on your studies without the stress of rent. We provide <strong>100% free accommodation</strong> for all international students throughout their stay.</p>
        </div>

        <div class="card">
            <h3>Scholarship Advantage</h3>
            <p>We believe in accessible education. Your <strong>First Year Tuition is Free</strong>. Experience our campus culture with zero tuition burden.</p>
        </div>

        <div class="card">
            <h3>Flexible Payment</h3>
            <p>For the remaining 3 years, the fee is only <strong>$300 per year</strong>. Best of all? You can pay this <strong>after arrival</strong> in Thailand.</p>
        </div>
    </div>
</div>

<footer>
    <p>&copy; 2026 Sakhyaputra Campus, Thailand. All Rights Reserved.</p>
    <p>Open to students from all countries.</p>
</footer>

</body>
</html>
