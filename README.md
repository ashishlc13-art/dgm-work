<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project Completion Report | D Go</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --brand-primary: #1e3a8a; /* Deep Navy */
            --brand-secondary: #3b82f6; /* Professional Blue */
            --accent-success: #059669; /* Emerald Green */
            --bg-light: #f8fafc;
            --white: #ffffff;
            --text-dark: #1e293b;
            --text-muted: #64748b;
            --border: #e2e8f0;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        .container {
            max-width: 1000px;
            margin: 40px auto;
            background: var(--white);
            padding: 50px;
            border-radius: 8px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
            border: 1px solid var(--border);
        }

        /* Header Section */
        header {
            border-bottom: 3px solid var(--brand-primary);
            padding-bottom: 20px;
            margin-bottom: 40px;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
        }

        .header-title h1 {
            margin: 0;
            font-size: 28px;
            color: var(--brand-primary);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .header-meta {
            text-align: right;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        /* Summary Cards */
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            margin-bottom: 40px;
        }

        .summary-card {
            background: #f1f5f9;
            padding: 25px;
            border-radius: 12px;
            border-left: 5px solid var(--brand-secondary);
        }

        .summary-card h3 {
            margin-top: 0;
            color: var(--brand-primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        /* Strategy Section */
        .strategy-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin: 30px 0;
        }

        .strategy-box {
            border: 1px solid var(--border);
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            transition: all 0.3s ease;
        }

        .strategy-box:hover {
            border-color: var(--brand-secondary);
            background: #fdfdfd;
        }

        .strategy-box i {
            font-size: 24px;
            color: var(--brand-secondary);
            margin-bottom: 10px;
        }

        /* Financial Comparison Table */
        .financial-section {
            margin: 50px 0;
        }

        .financial-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            font-size: 0.95rem;
        }

        .financial-table th {
            background: var(--brand-primary);
            color: white;
            padding: 15px;
            text-align: left;
        }

        .financial-table td {
            padding: 15px;
            border-bottom: 1px solid var(--border);
        }

        .market-rate {
            color: var(--text-muted);
            text-decoration: line-through;
            font-weight: 500;
        }

        .actual-cost {
            color: var(--accent-success);
            font-weight: 700;
            background: #ecfdf5;
            padding: 5px 12px;
            border-radius: 20px;
            display: inline-block;
        }

        .total-row {
            background: #f8fafc;
            font-weight: bold;
            font-size: 1.1rem;
        }

        /* Media Link Buttons */
        .links-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin-top: 30px;
        }

        .media-button {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 10px;
            background: var(--white);
            border: 1px solid var(--brand-secondary);
            color: var(--brand-secondary);
            text-decoration: none;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: 600;
            transition: all 0.2s ease;
            text-align: center;
        }

        .media-button:hover {
            background: var(--brand-secondary);
            color: white;
            box-shadow: 0 4px 10px rgba(59, 130, 246, 0.3);
        }

        /* Global Strategy Tag */
        .impact-tag {
            background: linear-gradient(to right, #1e3a8a, #3b82f6);
            color: white;
            padding: 30px;
            border-radius: 12px;
            margin: 40px 0;
        }

        @media print {
            body { background: white; }
            .container { box-shadow: none; border: none; width: 100%; max-width: 100%; }
            .media-button { border: 1px solid #ccc; }
        }

        @media (max-width: 768px) {
            .grid-2, .strategy-container, .links-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <div class="header-title">
            <h1>Dimag Ghochne Manche</h1>
            <p style="margin:5px 0; color:var(--text-muted)">Project Completion & Media Impact Report</p>
        </div>
        <div class="header-meta">
            <strong>Lead: Aashish Lamichhane</strong><br>
            Date: April 2026<br>
            Partners: D Go x Ujwal Thapa Foundation
        </div>
    </header>

    <div class="grid-2">
        <div class="summary-card">
            <h3><i class="fas fa-rocket"></i> Executive Summary</h3>
            <p>Led end-to-end branding and distribution of the 1h 50m documentary. This project successfully executed the <strong>Soft Launch for D Go’s new identity</strong>, positioning us as a socially responsible leader in the Nepali OTT space.</p>
        </div>
        <div class="summary-card" style="border-left-color: var(--accent-success);">
            <h3><i class="fas fa-shield-alt"></i> Brand Equity</h3>
            <p>Achieved massive visibility across <strong>16 major media outlets</strong> with <strong>Zero Marketing Spend</strong>. This preserved company capital while building high-level professional credibility.</p>
        </div>
    </div>

    <h2 style="color: var(--brand-primary); border-left: 4px solid var(--brand-primary); padding-left: 15px;">Strategic Branding Execution</h2>
    <div class="strategy-container">
        <div class="strategy-box">
            <i class="fas fa-eye"></i>
            <h4>Visual Identity</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">New D Go branding assets produced with BLQ team.</p>
        </div>
        <div class="strategy-box">
            <i class="fas fa-bullhorn"></i>
            <h4>Engagement</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">5 targeted viral clips distributed for organic reach.</p>
        </div>
        <div class="strategy-box">
            <i class="fas fa-pen-fancy"></i>
            <h4>Editorial PR</h4>
            <p style="font-size: 0.85rem; color: var(--text-muted);">"Reality over Pranks" angle secured nationwide news slots.</p>
        </div>
    </div>

    <div class="financial-section">
        <h2 style="color: var(--brand-primary); border-left: 4px solid var(--brand-primary); padding-left: 15px;">Financial Value Audit</h2>
        <table class="financial-table">
            <thead>
                <tr>
                    <th>Media Category</th>
                    <th>Platform Coverage</th>
                    <th>Estimated Market Rate</th>
                    <th>D Go Actual Cost</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Top-Tier Portals</strong></td>
                    <td>Setopati, Onlinekhabar, Nagarik News</td>
                    <td class="market-rate">NPR 85,000</td>
                    <td><span class="actual-cost">NPR 0</span></td>
                </tr>
                <tr>
                    <td><strong>Social Authority</strong></td>
                    <td>Routine of Nepal Banda (RONB)</td>
                    <td class="market-rate">NPR 65,000</td>
                    <td><span class="actual-cost">NPR 0</span></td>
                </tr>
                <tr>
                    <td><strong>Mainstream News</strong></td>
                    <td>Baahrakhari, Lokaantar, Nepal Khabar, etc.</td>
                    <td class="market-rate">NPR 75,000</td>
                    <td><span class="actual-cost">NPR 0</span></td>
                </tr>
                <tr>
                    <td><strong>Tech & Business</strong></td>
                    <td>Techpana, ICT Frame, Bizpati, etc.</td>
                    <td class="market-rate">NPR 55,000</td>
                    <td><span class="actual-cost">NPR 0</span></td>
                </tr>
                <tr>
                    <td><strong>Creative Assets</strong></td>
                    <td>5 Social Media Video Clips</td>
                    <td class="market-rate">NPR 20,000</td>
                    <td><span class="actual-cost">NPR 0</span></td>
                </tr>
                <tr class="total-row">
                    <td colspan="2" style="text-align: right; padding-right: 20px;">TOTAL EARNED MEDIA VALUE</td>
                    <td style="color: var(--brand-primary);">NPR 3,00,000</td>
                    <td style="color: var(--accent-success); font-size: 1.3rem;">NPR 0</td>
                </tr>
            </tbody>
        </table>
        <p style="font-size: 0.85rem; color: var(--text-muted); margin-top: 15px; font-style: italic;">
            * This NPR 3,00,000 value was secured through internal relationship management and professional "privilege," ensuring zero drain on company cash flow.
        </p>
    </div>

    <div class="impact-tag">
        <h3 style="margin-top: 0;"><i class="fas fa-globe-americas"></i> Global Diaspora Reach</h3>
        <p style="margin-bottom: 0; opacity: 0.9;">We successfully leveraged 16 verified news links to build credibility among the Nepali diaspora in the USA, Australia, and Europe. By highlighting that viewership supports the <strong>Ujwal Thapa Foundation</strong>, we converted passive viewers into purposeful advocates.</p>
    </div>

    <h2 style="color: var(--brand-primary); border-left: 4px solid var(--brand-primary); padding-left: 15px;">Media Coverage Appendix</h2>
    <p style="color: var(--text-muted); font-size: 0.9rem;">Click on any logo to view the live press coverage.</p>
    
    <div class="links-grid">
        <a href="https://setopati.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Setopati</a>
        <a href="https://onlinekhabar.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Onlinekhabar</a>
        <a href="#" target="_blank" class="media-button"><i class="fas fa-link"></i> Online Pana</a>
        <a href="https://nepalkhabar.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Nepal Khabar</a>
        <a href="#" target="_blank" class="media-button"><i class="fas fa-link"></i> Artapana</a>
        <a href="#" target="_blank" class="media-button"><i class="fas fa-link"></i> Arthapath</a>
        <a href="#" target="_blank" class="media-button"><i class="fas fa-link"></i> Artha Chautari</a>
        <a href="https://ictframe.com" target="_blank" class="media-button"><i class="fas fa-link"></i> ICT Frame</a>
        <a href="https://baahrakhari.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Baahrakhari</a>
        <a href="#" target="_blank" class="media-button"><i class="fas fa-link"></i> Breaknlinks</a>
        <a href="https://bizpati.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Bizpati</a>
        <a href="https://lokaantar.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Lokaantar</a>
        <a href="https://techpana.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Techpana</a>
        <a href="https://nagariknews.nagariknetwork.com" target="_blank" class="media-button"><i class="fas fa-link"></i> Nagarik News</a>
        <a href="#" target="_blank" class="media-button"><i class="fab fa-facebook"></i> RONB (Post)</a>
        <a href="#" target="_blank" class="media-button"><i class="fab fa-facebook"></i> Online Pana</a>
    </div>

    <footer style="margin-top: 60px; border-top: 1px solid var(--border); padding-top: 20px; text-align: center; color: var(--text-muted); font-size: 0.8rem;">
        CO# dgm-work
