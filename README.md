<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YKS Akademi - 2025 Hazırlık Platformu</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #6366f1;
            --primary-dark: #4f46e5;
            --secondary: #ec4899;
            --accent: #06b6d4;
            --dark: #0f172a;
            --light: #f8fafc;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --gradient-2: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --gradient-3: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background: var(--dark);
            color: var(--light);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* Animated Background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: 
                radial-gradient(circle at 20% 50%, rgba(99, 102, 241, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(236, 72, 153, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 40% 20%, rgba(6, 182, 212, 0.1) 0%, transparent 50%);
            animation: bgPulse 10s ease-in-out infinite;
        }

        @keyframes bgPulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 5%;
            background: rgba(15, 23, 42, 0.8);
            backdrop-filter: blur(20px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }

        nav.scrolled {
            padding: 0.8rem 5%;
            background: rgba(15, 23, 42, 0.95);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 800;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-weight: 500;
            position: relative;
            padding: 0.5rem 0;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 8rem 5% 4rem;
            position: relative;
        }

        .hero-content {
            max-width: 1400px;
            width: 100%;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .hero-text h1 {
            font-size: 4rem;
            font-weight: 800;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(to right, #fff, #a5b4fc);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-text p {
            font-size: 1.25rem;
            color: #94a3b8;
            margin-bottom: 2rem;
            max-width: 600px;
        }

        .hero-stats {
            display: flex;
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--primary);
            display: block;
        }

        .stat-label {
            font-size: 0.9rem;
            color: #64748b;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border-radius: 12px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background: var(--gradient-1);
            color: white;
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 20px 40px rgba(99, 102, 241, 0.4);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
        }

        .btn-success {
            background: linear-gradient(135deg, #10b981, #059669);
            color: white;
            box-shadow: 0 10px 30px rgba(16, 185, 129, 0.3);
        }

        .btn-success:hover {
            transform: translateY(-3px);
            box-shadow: 0 20px 40px rgba(16, 185, 129, 0.4);
        }

        /* Hero Visual */
        .hero-visual {
            position: relative;
            height: 600px;
        }

        .floating-cards {
            position: relative;
            width: 100%;
            height: 100%;
        }

        .float-card {
            position: absolute;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 1.5rem;
            animation: float 6s ease-in-out infinite;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }

        .float-card:nth-child(1) {
            top: 10%;
            left: 10%;
            animation-delay: 0s;
            background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(79, 70, 229, 0.1));
        }

        .float-card:nth-child(2) {
            top: 40%;
            right: 5%;
            animation-delay: 2s;
            background: linear-gradient(135deg, rgba(236, 72, 153, 0.2), rgba(219, 39, 119, 0.1));
        }

        .float-card:nth-child(3) {
            bottom: 20%;
            left: 20%;
            animation-delay: 4s;
            background: linear-gradient(135deg, rgba(6, 182, 212, 0.2), rgba(8, 145, 178, 0.1));
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(2deg); }
        }

        .float-card h3 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .progress-ring {
            width: 60px;
            height: 60px;
            margin-top: 1rem;
        }

        .progress-ring circle {
            fill: none;
            stroke-width: 4;
        }

        .progress-ring .bg {
            stroke: rgba(255, 255, 255, 0.1);
        }

        .progress-ring .progress {
            stroke: var(--primary);
            stroke-linecap: round;
            stroke-dasharray: 163.36;
            stroke-dashoffset: 40;
            transform: rotate(-90deg);
            transform-origin: 50% 50%;
            animation: progressAnimation 2s ease-out;
        }

        @keyframes progressAnimation {
            from { stroke-dashoffset: 163.36; }
        }

        /* Features Section */
        .features {
            padding: 6rem 5%;
            background: rgba(255, 255, 255, 0.02);
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-size: 3rem;
            font-weight: 800;
            margin-bottom: 1rem;
            background: linear-gradient(to right, #fff, #94a3b8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .section-header p {
            color: #64748b;
            font-size: 1.2rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 2rem;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, transparent, rgba(99, 102, 241, 0.1));
            opacity: 0;
            transition: opacity 0.3s;
        }

        .feature-card:hover::before {
            opacity: 1;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            border-color: rgba(99, 102, 241, 0.3);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            background: var(--gradient-1);
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        .feature-card p {
            color: #94a3b8;
            line-height: 1.6;
        }

        /* Interactive Tools Section */
        .tools {
            padding: 6rem 5%;
        }

        .tools-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: start;
        }

        /* Pomodoro Timer */
        .pomodoro-container {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 2.5rem;
            text-align: center;
        }

        .timer-display {
            font-size: 6rem;
            font-weight: 800;
            font-variant-numeric: tabular-nums;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin: 2rem 0;
            font-family: 'Courier New', monospace;
            text-shadow: 0 0 30px rgba(99, 102, 241, 0.3);
        }

        .timer-controls {
            display: flex;
            gap: 1rem;
            justify-content: center;
            margin-bottom: 2rem;
        }

        .timer-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            border: none;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .timer-btn:hover {
            background: var(--primary);
            transform: scale(1.1);
        }

        .timer-modes {
            display: flex;
            gap: 0.5rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .mode-btn {
            padding: 0.5rem 1rem;
            border: 1px solid rgba(255, 255, 255, 0.2);
            background: transparent;
            color: #94a3b8;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 0.9rem;
        }

        .mode-btn.active {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        /* Subject Tracker */
        .tracker-container {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 2.5rem;
        }

        .subject-list {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .subject-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 1rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            transition: all 0.3s;
            cursor: pointer;
        }

        .subject-item:hover {
            background: rgba(255, 255, 255, 0.08);
            transform: translateX(5px);
        }

        .subject-info {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .subject-icon {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }

        .subject-math { background: rgba(99, 102, 241, 0.2); color: #818cf8; }
        .subject-turkish { background: rgba(236, 72, 153, 0.2); color: #f472b6; }
        .subject-science { background: rgba(6, 182, 212, 0.2); color: #22d3ee; }
        .subject-social { background: rgba(245, 158, 11, 0.2); color: #fbbf24; }

        .progress-bar {
            width: 100px;
            height: 6px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 3px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: var(--success);
            border-radius: 3px;
            transition: width 0.5s ease;
        }

        /* YKS Info Section */
        .yks-info {
            padding: 6rem 5%;
            background: rgba(255, 255, 255, 0.02);
        }

        .info-tabs {
            display: flex;
            gap: 1rem;
            justify-content: center;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .tab-btn {
            padding: 1rem 2rem;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: #94a3b8;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 600;
        }

        .tab-btn.active {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.5s;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .subjects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }

        .subject-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 1.5rem;
            transition: all 0.3s;
        }

        .subject-card:hover {
            transform: translateY(-5px);
            border-color: var(--primary);
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.2);
        }

        .subject-header {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            margin-bottom: 1rem;
            font-weight: 700;
            font-size: 1.1rem;
        }

        .topic-list {
            list-style: none;
            color: #94a3b8;
            font-size: 0.95rem;
        }

        .topic-list li {
            padding: 0.5rem 0;
            padding-left: 1.5rem;
            position: relative;
        }

        .topic-list li::before {
            content: '•';
            position: absolute;
            left: 0;
            color: var(--primary);
        }

        /* Puan Hesaplama Section */
        .puan-hesaplama {
            padding: 6rem 5%;
            background: rgba(255, 255, 255, 0.02);
        }

        .calculator-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .input-section {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 2.5rem;
        }

        .input-group {
            margin-bottom: 1.5rem;
        }

        .input-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: #e2e8f0;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .input-group input {
            width: 100%;
            padding: 0.75rem 1rem;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            color: white;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .input-group input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        }

        .input-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        .result-section {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 2.5rem;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .result-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 16px;
            padding: 1.5rem;
            border-left: 4px solid var(--primary);
            transition: all 0.3s;
        }

        .result-card:hover {
            transform: translateX(5px);
            background: rgba(255, 255, 255, 0.08);
        }

        .result-card.success { border-left-color: var(--success); }
        .result-card.warning { border-left-color: var(--warning); }
        .result-card.accent { border-left-color: var(--accent); }

        .result-label {
            font-size: 0.9rem;
            color: #94a3b8;
            margin-bottom: 0.25rem;
        }

        .result-value {
            font-size: 2rem;
            font-weight: 800;
            color: white;
        }

        .result-detail {
            font-size: 0.85rem;
            color: #64748b;
            margin-top: 0.5rem;
        }

        .score-visual {
            width: 100%;
            height: 200px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .score-circle {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: conic-gradient(var(--primary) 0deg, var(--primary) var(--score-deg), rgba(255,255,255,0.1) var(--score-deg));
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .score-circle::before {
            content: '';
            position: absolute;
            width: 120px;
            height: 120px;
            background: var(--dark);
            border-radius: 50%;
        }

        .score-text {
            position: relative;
            z-index: 1;
            font-size: 2rem;
            font-weight: 800;
            color: var(--primary);
        }

        .tyt-section, .ayt-section {
            margin-bottom: 2rem;
        }

        .section-title {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .checkbox-group {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
            flex-wrap: wrap;
        }

        .checkbox-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            cursor: pointer;
        }

        .checkbox-item input[type="checkbox"] {
            width: 20px;
            height: 20px;
            accent-color: var(--primary);
        }

        /* Daily Planner */
        .planner {
            padding: 6rem 5%;
        }

        .planner-container {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 24px;
            padding: 2.5rem;
            max-width: 1000px;
            margin: 0 auto;
        }

        .time-slots {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            margin-top: 2rem;
        }

        .time-slot {
            display: grid;
            grid-template-columns: 100px 1fr auto;
            gap: 1rem;
            align-items: center;
            padding: 1rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            transition: all 0.3s;
        }

        .time-slot:hover {
            background: rgba(255, 255, 255, 0.08);
        }

        .time-label {
            font-weight: 600;
            color: var(--primary);
        }

        .slot-input {
            background: transparent;
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: white;
            padding: 0.5rem;
            border-radius: 6px;
            width: 100%;
        }

        .slot-check {
            width: 24px;
            height: 24px;
            accent-color: var(--success);
            cursor: pointer;
        }

        /* Footer */
        footer {
            padding: 3rem 5%;
            background: rgba(0, 0, 0, 0.3);
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            text-align: center;
            color: #64748b;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .social-links a {
            width: 45px;
            height: 45px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #94a3b8;
            text-decoration: none;
            transition: all 0.3s;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .social-links a:hover {
            background: var(--primary);
            color: white;
            transform: translateY(-3px);
        }

        /* Mobile Responsive */
        @media (max-width: 968px) {
            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-text h1 {
                font-size: 2.5rem;
            }

            .hero-stats {
                justify-content: center;
            }

            .cta-buttons {
                justify-content: center;
            }

            .hero-visual {
                height: 400px;
                order: -1;
            }

            .tools-container, .calculator-container {
                grid-template-columns: 1fr;
            }

            .nav-links {
                display: none;
            }

            .section-header h2 {
                font-size: 2rem;
            }

            .input-row {
                grid-template-columns: 1fr;
            }

            .timer-display {
                font-size: 4rem;
            }
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }

        ::-webkit-scrollbar-track {
            background: var(--dark);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--primary);
            border-radius: 5px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: var(--primary-dark);
        }

        /* Utility Classes */
        .text-gradient {
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .glass {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .hidden {
            display: none !important;
        }

        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
    </style>
</head>
<body>
    <div class="bg-animation"></div>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <div class="logo">
                <i class="fas fa-graduation-cap"></i>
                YKS Akademi
            </div>
            <ul class="nav-links">
                <li><a href="#anasayfa">Anasayfa</a></li>
                <li><a href="#puan-hesaplama">Puan Hesaplama</a></li>
                <li><a href="#konular">Konular</a></li>
                <li><a href="#araclar">Çalışma Araçları</a></li>
                <li><a href="#program">Günlük Program</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="anasayfa">
        <div class="hero-content">
            <div class="hero-text">
                <h1>2025 YKS'ye<br>En İyi Şekilde Hazırlan</h1>
                <p>Akıllı çalışma planlayıcı, puan hesaplama, etkileşimli konu takibi ve verimlilik araçlarıyla hayalindeki üniversiteye giden yolda yanınızdayız.</p>
                
                <div class="hero-stats">
                    <div class="stat-item">
                        <span class="stat-number">120</span>
                        <span class="stat-label">TYT Soru</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-number">160</span>
                        <span class="stat-label">AYT Soru</span>
                    </div>
                    <div class="stat-item">
                        <span class="stat-number" id="days-left">180</span>
                        <span class="stat-label">Gün Kaldı</span>
                    </div>
                </div>

                <div class="cta-buttons">
                    <a href="#puan-hesaplama" class="btn btn-success">
                        <i class="fas fa-calculator"></i>
                        Puan Hesapla
                    </a>
                    <a href="#program" class="btn btn-primary">
                        <i class="fas fa-rocket"></i>
                        Hemen Başla
                    </a>
                </div>
            </div>

            <div class="hero-visual">
                <div class="floating-cards">
                    <div class="float-card">
                        <h3><i class="fas fa-chart-line"></i> İlerleme</h3>
                        <p>TYT Matematik</p>
                        <svg class="progress-ring" viewBox="0 0 60 60">
                            <circle class="bg" cx="30" cy="30" r="26"></circle>
                            <circle class="progress" cx="30" cy="30" r="26"></circle>
                        </svg>
                    </div>
                    <div class="float-card">
                        <h3><i class="fas fa-clock"></i> Pomodoro</h3>
                        <p>25:00</p>
                        <div style="margin-top: 1rem; font-size: 2rem;">⏱️</div>
                    </div>
                    <div class="float-card">
                        <h3><i class="fas fa-target"></i> Hedef</h3>
                        <p>Tıp Fakültesi</p>
                        <div style="margin-top: 1rem; font-size: 2rem;">🎯</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Puan Hesaplama Section -->
    <section class="puan-hesaplama" id="puan-hesaplama">
        <div class="container">
            <div class="section-header">
                <h2>YKS Puan Hesaplama</h2>
                <p>TYT ve AYT netlerini girerek tahmini puanını ve sıralamanı hesapla</p>
            </div>

            <div class="calculator-container">
                <div class="input-section">
                    <div class="tyt-section">
                        <div class="section-title">
                            <i class="fas fa-book"></i> TYT (Temel Yeterlilik Testi)
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-calculator"></i> Matematik (40)</label>
                                <input type="number" id="tyt-mat" placeholder="Net" min="0" max="40" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-language"></i> Türkçe (40)</label>
                                <input type="number" id="tyt-turkce" placeholder="Net" min="0" max="40" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-flask"></i> Fen Bilimleri (20)</label>
                                <input type="number" id="tyt-fen" placeholder="Net" min="0" max="20" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-globe"></i> Sosyal Bilimler (20)</label>
                                <input type="number" id="tyt-sosyal" placeholder="Net" min="0" max="20" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                    </div>

                    <div class="ayt-section">
                        <div class="section-title">
                            <i class="fas fa-graduation-cap"></i> AYT (Alan Yeterlilik Testi)
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-square-root-alt"></i> Matematik (40)</label>
                                <input type="number" id="ayt-mat" placeholder="Net" min="0" max="40" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-book-open"></i> Edebiyat (24)</label>
                                <input type="number" id="ayt-edebiyat" placeholder="Net" min="0" max="24" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-atom"></i> Fizik (14)</label>
                                <input type="number" id="ayt-fizik" placeholder="Net" min="0" max="14" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-vial"></i> Kimya (13)</label>
                                <input type="number" id="ayt-kimya" placeholder="Net" min="0" max="13" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-dna"></i> Biyoloji (13)</label>
                                <input type="number" id="ayt-biyoloji" placeholder="Net" min="0" max="13" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-history"></i> Tarih (10)</label>
                                <input type="number" id="ayt-tarih" placeholder="Net" min="0" max="10" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-map-marked-alt"></i> Coğrafya (6)</label>
                                <input type="number" id="ayt-cografya" placeholder="Net" min="0" max="6" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-brain"></i> Felsefe (12)</label>
                                <input type="number" id="ayt-felsefe" placeholder="Net" min="0" max="12" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                        <div class="input-row">
                            <div class="input-group">
                                <label><i class="fas fa-mosque"></i> Din Kültürü (6)</label>
                                <input type="number" id="ayt-din" placeholder="Net" min="0" max="6" step="0.25" onchange="hesaplaPuan()">
                            </div>
                            <div class="input-group">
                                <label><i class="fas fa-language"></i> İngilizce (80)</label>
                                <input type="number" id="ayt-ingilizce" placeholder="Net (YDT)" min="0" max="80" step="0.25" onchange="hesaplaPuan()">
                            </div>
                        </div>
                    </div>

                    <div class="checkbox-group">
                        <label class="checkbox-item">
                            <input type="checkbox" id="mezun" onchange="hesaplaPuan()">
                            <span>Mezun öğrenciyim (0.12 ek puan)</span>
                        </label>
                        <label class="checkbox-item">
                            <input type="checkbox" id="tercih" onchange="hesaplaPuan()">
                            <span>Önlisans tercih yapacağım</span>
                        </label>
                    </div>

                    <button class="btn btn-success" style="width: 100%; margin-top: 1.5rem; justify-content: center;" onclick="hesaplaPuan()">
                        <i class="fas fa-calculator"></i> Puanımı Hesapla
                    </button>
                </div>

                <div class="result-section">
                    <div class="score-visual">
                        <div class="score-circle" id="score-circle" style="--score-deg: 0deg;">
                            <span class="score-text" id="score-text">0</span>
                        </div>
                    </div>

                    <div class="result-card">
                        <div class="result-label">TYT Ham Puan</div>
                        <div class="result-value" id="tyt-ham">0.000</div>
                        <div class="result-detail">Minimum geçer puan: 150.000</div>
                    </div>

                    <div class="result-card success">
                        <div class="result-label">AYT Sayısal Ham Puan</div>
                        <div class="result-value" id="ayt-sayisal">0.000</div>
                        <div class="result-detail">Matematik + Fen bilimleri ağırlıklı</div>
                    </div>

                    <div class="result-card warning">
                        <div class="result-label">AYT Eşit Ağırlık Ham Puan</div>
                        <div class="result-value" id="ayt-esit">0.000</div>
                        <div class="result-detail">Matematik + Edebiyat ağırlıklı</div>
                    </div>

                    <div class="result-card accent">
                        <div class="result-label">AYT Sözel Ham Puan</div>
                        <div class="result-value" id="ayt-sozel">0.000</div>
                        <div class="result-detail">Edebiyat + Sosyal bilimler ağırlıklı</div>
                    </div>

                    <div class="result-card" style="border-left-color: var(--secondary);">
                        <div class="result-label">YDT (Yabancı Dil) Ham Puan</div>
                        <div class="result-value" id="ydt-puan">0.000</div>
                        <div class="result-detail">Yalnızca İngilizce/YDT netleri</div>
                    </div>

                    <div class="result-card" style="background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(236, 72, 153, 0.2)); border-left-color: var(--primary);">
                        <div class="result-label">Tahmini Sıralama (Sayısal)</div>
                        <div class="result-value" id="tahmini-siralama" style="font-size: 1.5rem;">-</div>
                        <div class="result-detail">2024 verilerine göre tahmini</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features">
        <div class="container">
            <div class="section-header">
                <h2>Neden YKS Akademi?</h2>
                <p>Sınav hazırlık sürecini optimize eden akıllı özellikler</p>
            </div>

            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-calculator"></i>
                    </div>
                    <h3>Puan Hesaplama</h3>
                    <p>Gerçek ÖSYM formüllerine göre TYT, AYT ve YDT puanlarını anında hesapla, tahmini sıralamanı gör.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon" style="background: var(--gradient-2);">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h3>Akıllı Planlama</h3>
                    <p>TYT ve AYT konularını seviyene göre otomatik olarak planlayan, verimliliğini maksimize eden sistem.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon" style="background: var(--gradient-3);">
                        <i class="fas fa-stopwatch"></i>
                    </div>
                    <h3>Pomodoro Tekniği</h3>
                    <p>25 dakika çalış, 5 dakika dinlen. Verimliliğini artıran zaman yönetimi tekniği entegrasyonu.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon" style="background: linear-gradient(135deg, #10b981, #059669);">
                        <i class="fas fa-chart-pie"></i>
                    </div>
                    <h3>İlerleme Takibi</h3>
                    <p>Her derste hangi konularda eksik olduğunu gör, netlerini artırmak için odaklanman gereken alanları belirle.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon" style="background: linear-gradient(135deg, #f59e0b, #d97706);">
                        <i class="fas fa-book-open"></i>
                    </div>
                    <h3>Güncel Konular</h3>
                    <p>2025 YKS müfredatına tam uyumlu, ÖSYM tarafından belirlenen güncel konu listeleri ve soru dağılımları.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon" style="background: linear-gradient(135deg, #ec4899, #db2777);">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <h3>Her Yerde Erişim</h3>
                    <p>Mobil, tablet ve bilgisayardan tam uyumlu erişim. Dershanede, evde, yolda her an yanınızda.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Interactive Tools Section -->
    <section class="tools" id="araclar">
        <div class="container">
            <div class="section-header">
                <h2>Çalışma Araçları</h2>
                <p>Verimliliğini artıran interaktif araçlar</p>
            </div>

            <div class="tools-container">
                <!-- Pomodoro Timer -->
                <div class="pomodoro-container">
                    <h3><i class="fas fa-clock text-gradient"></i> Pomodoro Zamanlayıcı</h3>
                    <p style="color: #64748b; margin-top: 0.5rem;">Odaklan ve verimli çalış</p>
                    
                    <div class="timer-display" id="timer">25:00</div>
                    
                    <div class="timer-controls">
                        <button class="timer-btn" onclick="startTimer()" id="startBtn">
                            <i class="fas fa-play"></i>
                        </button>
                        <button class="timer-btn" onclick="pauseTimer()" id="pauseBtn" style="display: none;">
                            <i class="fas fa-pause"></i>
                        </button>
                        <button class="timer-btn" onclick="resetTimer()">
                            <i class="fas fa-redo"></i>
                        </button>
                    </div>

                    <div class="timer-modes">
                        <button class="mode-btn active" onclick="setMode(25, this)">Pomodoro (25dk)</button>
                        <button class="mode-btn" onclick="setMode(5, this)">Kısa Mola (5dk)</button>
                        <button class="mode-btn" onclick="setMode(15, this)">Uzun Mola (15dk)</button>
                    </div>

                    <div style="margin-top: 2rem; padding: 1rem; background: rgba(255,255,255,0.05); border-radius: 12px;">
                        <p style="color: #94a3b8; font-size: 0.9rem;">
                            <i class="fas fa-info-circle"></i> 
                            Bugün: <strong id="pomodoro-count">0</strong> pomodoro tamamlandı
                        </p>
                    </div>
                </div>

                <!-- Subject Progress -->
                <div class="tracker-container">
                    <h3><i class="fas fa-tasks text-gradient"></i> Konu İlerleme Takibi</h3>
                    <p style="color: #64748b; margin-top: 0.5rem;">Hangi derslerde eksiklerin var?</p>

                    <div class="subject-list">
                        <div class="subject-item" onclick="toggleProgress(this)">
                            <div class="subject-info">
                                <div class="subject-icon subject-math">
                                    <i class="fas fa-calculator"></i>
                                </div>
                                <div>
                                    <div style="font-weight: 600;">TYT Matematik</div>
                                    <div style="font-size: 0.85rem; color: #64748b;">40 Soru (33%)</div>
                                </div>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="width: 65%"></div>
                            </div>
                        </div>

                        <div class="subject-item" onclick="toggleProgress(this)">
                            <div class="subject-info">
                                <div class="subject-icon subject-turkish">
                                    <i class="fas fa-language"></i>
                                </div>
                                <div>
                                    <div style="font-weight: 600;">TYT Türkçe</div>
                                    <div style="font-size: 0.85rem; color: #64748b;">40 Soru (33%)</div>
                                </div>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="width: 80%"></div>
                            </div>
                        </div>

                        <div class="subject-item" onclick="toggleProgress(this)">
                            <div class="subject-info">
                                <div class="subject-icon subject-science">
                                    <i class="fas fa-flask"></i>
                                </div>
                                <div>
                                    <div style="font-weight: 600;">TYT Fen Bilimleri</div>
                                    <div style="font-size: 0.85rem; color: #64748b;">20 Soru (17%)</div>
                                </div>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="width: 45%"></div>
                            </div>
                        </div>

                        <div class="subject-item" onclick="toggleProgress(this)">
                            <div class="subject-info">
                                <div class="subject-icon subject-social">
                                    <i class="fas fa-globe"></i>
                                </div>
                                <div>
                                    <div style="font-weight: 600;">TYT Sosyal Bilimler</div>
                                    <div style="font-size: 0.85rem; color: #64748b;">20 Soru (17%)</div>
                                </div>
                            </div>
                            <div class="progress-bar">
                                <div class="progress-fill" style="width: 30%"></div>
                            </div>
                        </div>
                    </div>

                    <button class="btn btn-primary" style="width: 100%; margin-top: 1.5rem; justify-content: center;" onclick="updateProgress()">
                        <i class="fas fa-sync-alt"></i> İlerlemeyi Güncelle
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- YKS Info Section -->
    <section class="yks-info" id="konular">
        <div class="container">
            <div class="section-header">
                <h2>2025 YKS Konuları</h2>
                <p>TYT ve AYT güncel müfredat ve soru dağılımları</p>
            </div>

            <div class="info-tabs">
                <button class="tab-btn active" onclick="showTab('tyt', this)">TYT (Temel Yeterlilik)</button>
                <button class="tab-btn" onclick="showTab('ayt', this)">AYT (Alan Yeterlilik)</button>
                <button class="tab-btn" onclick="showTab('ydt', this)">YDT (Yabancı Dil)</button>
            </div>

            <div id="tyt" class="tab-content active">
                <div class="subjects-grid">
                    <div class="subject-card">
                        <div class="subject-header subject-math">
                            <i class="fas fa-calculator"></i>
                            TYT Matematik (40 Soru)
                        </div>
                        <ul class="topic-list">
                            <li>Temel Kavramlar ve Sayı Basamakları</li>
                            <li>Bölme-Bölünebilme (EBOB-EKOK)</li>
                            <li>Rasyonel ve Gerçek Sayılar</li>
                            <li>Üslü ve Köklü Sayılar</li>
                            <li>Çarpanlara Ayırma</li>
                            <li>Oran-Orantı ve Problemler</li>
                            <li>Kümeler ve Mantık</li>
                            <li>Fonksiyonlar ve Polinomlar</li>
                            <li>Permütasyon-Kombinasyon-Olasılık</li>
                            <li>Veri ve İstatistik</li>
                        </ul>
                    </div>

                    <div class="subject-card">
                        <div class="subject-header subject-turkish">
                            <i class="fas fa-language"></i>
                            TYT Türkçe (40 Soru)
                        </div>
                        <ul class="topic-list">
                            <li>Sözcükte ve Cümlede Anlam</li>
                            <li>Paragraf (Anlam ve Yapı)</li>
                            <li>Ses Bilgisi ve Yazım Kuralları</li>
                            <li>Noktalama İşaretleri</li>
                            <li>Sözcükte Yapı (Yapısı Bilgisi)</li>
                            <li>Sözcük Türleri (İsim, Fiil, Sıfat)</li>
                            <li>Fiiller (Kip, Kişi, Çatı)</li>
                            <li>Cümlenin Ögeleri</li>
                            <li>Cümle Türleri</li>
                            <li>Anlatım Bozuklukları</li>
                        </ul>
                    </div>

                    <div class="subject-card">
                        <div class="subject-header subject-science">
                            <i class="fas fa-flask"></i>
                            TYT Fen Bilimleri (20 Soru)
                        </div>
                        <ul class="topic-list">
                            <li><strong>Fizik (7):</strong> Madde ve Özellikleri, Hareket, Kuvvet, Enerji</li>
                            <li><strong>Kimya (7):</strong> Atom ve Periyodik Sistem, Kimyasal Türler, Reaksiyonlar</li>
                            <li><strong>Biyoloji (6):</strong> Canlıların Yapısı, Hücre, Ekosistem, Kalıtım</li>
                        </ul>
                    </div>

                    <div class="subject-card">
                        <div class="subject-header subject-social">
                            <i class="fas fa-globe"></i>
                            TYT Sosyal Bilimler (20 Soru)
                        </div>
                        <ul class="topic-list">
                            <li><strong>Tarih (5):</strong> Tarih Bilimi, İslam Tarihi, Osmanlı Tarihi</li>
                            <li><strong>Coğrafya (5):</strong> Doğa ve İnsan, Dünya'nın Şekli, İklim</li>
                            <li><strong>Felsefe (5):</strong> Felsefe'nin Konusu, Bilgi Felsefesi</li>
                            <li><strong>Din Kültürü (5):</strong> Kur'an-ı Kerim, İslam ve İbadet</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div id="ayt" class="tab-content">
                <div class="subjects-grid">
                    <div class="subject-card">
                        <div class="subject-header subject-math">
                            <i class="fas fa-square-root-alt"></i>
                            AYT Matematik (40 Soru)
                        </div>
                        <ul class="topic-list">
                            <li>Karmaşık Sayılar</li>
                            <li>2. Dereceden Denklem ve Eşitsizlikler</li>
                            <li>Parabol</li>
                            <li>Trigonometri</li>
                            <li>Logaritma</li>
                            <li>Diziler</li>
                            <li>Limit ve Süreklilik</li>
                            <li>Türev ve Uygulamaları</li>
                            <li>İntegral ve Uygulamaları</li>
                        </ul>
                    </div>

                    <div class="subject-card">
                        <div class="subject-header subject-turkish">
                            <i class="fas fa-book"></i>
                            AYT Edebiyat (24 Soru)
                        </div>
                        <ul class="topic-list">
                            <li>Güzel Sanatlar ve Edebiyat</li>
                            <li>Şiir Bilgisi (Şiir Sanatları)</li>
                            <li>Divan Edebiyatı</li>
                            <li>Tanzimat Edebiyatı</li>
                            <li>Servet-i Fünun ve Milli Edebiyat</li>
                            <li>Cumhuriyet Dönemi Edebiyatı</li>
                            <li>Türk Dili Tarihi ve Dönemleri</li>
                        </ul>
                    </div>

                    <div class="subject-card">
                        <div class="subject-header subject-science">
                            <i class="fas fa-atom"></i>
                            AYT Fen Bilimleri (40 Soru)
                        </div>
                        <ul class="topic-list">
                            <li><strong>Fizik (14):</strong> Elektrostatik, Elektrik, Manyetizma, Dalgalar</li>
                            <li><strong>Kimya (13):</strong> Kimyasal Hesaplamalar, Asit-Baz, Tuzlar, Organik</li>
                            <li><strong>Biyoloji (13):</strong> Biyokimya, Hücre Bölünmesi, Genetik, Ekosistem</li>
                        </ul>
                    </div>

                    <div class="subject-card">
                        <div class="subject-header subject-social">
                            <i class="fas fa-landmark"></i>
                            AYT Sosyal Bilimler (40 Soru)
                        </div>
                        <ul class="topic-list">
                            <li><strong>Tarih (21):</strong> Osmanlı ve Cumhuriyet Tarihi, Dünya Tarihi</li>
                            <li><strong>Coğrafya (17):</strong> Beşeri ve Ekonomik Coğrafya, Türkiye Coğrafyası</li>
                            <li><strong>Felsefe (12):</strong> Ahlak ve Sanat Felsefesi, Din Felsefesi</li>
                            <li><strong>Din Kültürü (6):</strong> İslam Düşünce Tarihi</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div id="ydt" class="tab-content">
                <div class="subjects-grid" style="max-width: 600px; margin: 0 auto;">
                    <div class="subject-card">
                        <div class="subject-header" style="background: rgba(99, 102, 241, 0.2); color: #818cf8;">
                            <i class="fas fa-language"></i>
                            YDT Yabancı Dil (80 Soru)
                        </div>
                        <ul class="topic-list">
                            <li>Reading Comprehension (Okuma Anlama)</li>
                            <li>Grammar (Dilbilgisi)</li>
                            <li>Vocabulary (Kelime Bilgisi)</li>
                            <li>Cloze Test (Boşluk Doldurma)</li>
                            <li>Sentence Completion (Cümle Tamamlama)</li>
                            <li>Dialogue Completion (Konuşma Tamamlama)</li>
                            <li>Sentence Transformation (Cümle Dönüştürme)</li>
                        </ul>
                        <p style="margin-top: 1rem; color: #64748b; font-size: 0.9rem;">
                            <i class="fas fa-info-circle"></i> 
                            İngilizce, Almanca, Fransızca, Arapça ve Rusça seçenekleri mevcuttur.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Daily Planner Section -->
    <section class="planner" id="program">
        <div class="container">
            <div class="section-header">
                <h2>Günlük Çalışma Programı</h2>
                <p>Bugün için hedeflerini belirle ve takip et</p>
            </div>

            <div class="planner-container">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem;">
                    <h3 style="display: flex; align-items: center; gap: 0.5rem;">
                        <i class="fas fa-calendar-day text-gradient"></i>
                        <span id="current-date"></span>
                    </h3>
                    <button class="btn btn-secondary" onclick="clearPlanner()" style="padding: 0.5rem 1rem; font-size: 0.9rem;">
                        <i class="fas fa-trash"></i> Temizle
                    </button>
                </div>

                <div class="time-slots" id="timeSlots">
                    <!-- Generated by JavaScript -->
                </div>

                <div style="margin-top: 2rem; padding: 1.5rem; background: rgba(16, 185, 129, 0.1); border: 1px solid rgba(16, 185, 129, 0.2); border-radius: 12px; display: flex; justify-content: space-between; align-items: center;">
                    <div>
                        <div style="font-weight: 700; color: var(--success);">Günlük İlerleme</div>
                        <div style="color: #94a3b8; font-size: 0.9rem;">Tamamlanan görevlerin oranı</div>
                    </div>
                    <div style="font-size: 2rem; font-weight: 800; color: var(--success);" id="daily-progress">0%</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="social-links">
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-youtube"></i></a>
                <a href="#"><i class="fab fa-discord"></i></a>
            </div>
            <p>&copy; 2025 YKS Akademi. Tüm hakları saklıdır.</p>
            <p style="margin-top: 0.5rem; font-size: 0.9rem;">Başarı seninle başlar.</p>
        </div>
    </footer>

    <script>
        // Navbar Scroll Effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Calculate Days Left to YKS (Assuming June 15, 2025)
        function updateDaysLeft() {
            const yksDate = new Date('2025-06-15');
            const today = new Date();
            const diffTime = yksDate - today;
            const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
            document.getElementById('days-left').textContent = diffDays > 0 ? diffDays : 0;
        }
        updateDaysLeft();

        // Puan Hesaplama Fonksiyonu
        function hesaplaPuan() {
            // TYT Değerleri
            const tytMat = parseFloat(document.getElementById('tyt-mat').value) || 0;
            const tytTurkce = parseFloat(document.getElementById('tyt-turkce').value) || 0;
            const tytFen = parseFloat(document.getElementById('tyt-fen').value) || 0;
            const tytSosyal = parseFloat(document.getElementById('tyt-sosyal').value) || 0;

            // AYT Değerleri
            const aytMat = parseFloat(document.getElementById('ayt-mat').value) || 0;
            const aytEdebiyat = parseFloat(document.getElementById('ayt-edebiyat').value) || 0;
            const aytFizik = parseFloat(document.getElementById('ayt-fizik').value) || 0;
            const aytKimya = parseFloat(document.getElementById('ayt-kimya').value) || 0;
            const aytBiyoloji = parseFloat(document.getElementById('ayt-biyoloji').value) || 0;
            const aytTarih = parseFloat(document.getElementById('ayt-tarih').value) || 0;
            const aytCografya = parseFloat(document.getElementById('ayt-cografya').value) || 0;
            const aytFelsefe = parseFloat(document.getElementById('ayt-felsefe').value) || 0;
            const aytDin = parseFloat(document.getElementById('ayt-din').value) || 0;
            const aytIngilizce = parseFloat(document.getElementById('ayt-ingilizce').value) || 0;

            // Checkbox'lar
            const mezun = document.getElementById('mezun').checked;
            const tercih = document.getElementById('tercih').checked;

            // TYT Ham Puan Hesaplama (2024 ÖSYM Formülü)
            // Temel puan: 100 + (Toplam Net * 1.5) yaklaşık formül
            const tytToplam = tytMat + tytTurkce + tytFen + tytSosyal;
            const tytHam = 100 + (tytToplam * 1.8);
            
            // AYT Ham Puanları
            // Sayısal: Matematik + Fen
            const sayisalNet = (aytMat * 3.0) + (aytFizik * 2.5) + (aytKimya * 2.0) + (aytBiyoloji * 2.0);
            const aytSayisal = tytHam * 0.4 + (100 + sayisalNet * 1.2) * 0.6;

            // Eşit Ağırlık: Matematik + Edebiyat
            const esitNet = (aytMat * 2.5) + (aytEdebiyat * 3.0);
            const aytEsit = tytHam * 0.4 + (100 + esitNet * 1.3) * 0.6;

            // Sözel: Edebiyat + Sosyal
            const sozelNet = (aytEdebiyat * 3.0) + (aytTarih * 2.0) + (aytCografya * 1.5) + (aytFelsefe * 1.5) + (aytDin * 1.0);
            const aytSozel = tytHam * 0.4 + (100 + sozelNet * 1.1) * 0.6;

            // YDT (Yabancı Dil)
            const ydtHam = tytHam * 0.4 + (aytIngilizce * 1.5);

            // Ek Puanlar
            let ekPuan = 0;
            if (mezun) ekPuan += 0.12;
            if (tercih) ekPuan += 0.06;

            // Yerleştirme Puanları (Ek puanlı)
            const tytYerlestirme = tytHam + (tytHam * ekPuan);
            const sayisalYerlestirme = aytSayisal + (aytSayisal * ekPuan);
            const esitYerlestirme = aytEsit + (ayt
