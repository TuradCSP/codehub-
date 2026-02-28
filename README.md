[index.html](https://github.com/user-attachments/files/25629266/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Code Hub-TuradCsp</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --primary: #6366f1;
            --primary-dark: #4f46e5;
            --secondary: #ec4899;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
            --dark: #1e293b;
            --dark2: #334155;
            --light: #f8fafc;
            --gray: #64748b;
            --gold: #fbbf24;
            --silver: #9ca3af;
            --bronze: #b45309;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
            min-height: 100vh;
            color: var(--light);
        }

        /* Navigation */
        .navbar {
            background: rgba(30, 41, 59, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(99, 102, 241, 0.2);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 1.5rem;
            align-items: center;
        }

        .nav-link {
            color: var(--gray);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-link:hover, .nav-link.active {
            color: var(--primary);
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .points-badge {
            background: linear-gradient(135deg, var(--gold), #f59e0b);
            color: var(--dark);
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.875rem;
        }

        .btn {
            padding: 0.5rem 1.25rem;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 25px rgba(99, 102, 241, 0.5), 0 0 15px rgba(236, 72, 153, 0.3);
        }

        .btn-secondary {
            background: var(--dark2);
            color: var(--light);
            border: 1px solid rgba(255,255,255,0.1);
            animation: floatQuick 3s ease-in-out infinite;
        }

        .btn-secondary:hover {
            background: var(--dark);
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
        }

        .btn-success {
            background: linear-gradient(135deg, var(--success), #059669);
            color: white;
            animation: floatQuick 2.5s ease-in-out infinite;
        }

        .btn-success:hover {
            transform: translateY(-3px) scale(1.03);
            box-shadow: 0 8px 25px rgba(16, 185, 129, 0.5), 0 0 20px rgba(16, 185, 129, 0.3);
        }

        .btn-danger {
            background: linear-gradient(135deg, var(--danger), #dc2626);
            color: white;
        }

        .btn-danger:hover {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 25px rgba(239, 68, 68, 0.5);
        }

        /* Main Container */
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 6rem 2rem 2rem;
        }

        /* Page Sections */
        .page {
            display: none;
            animation: fadeIn 0.3s ease;
        }

        .page.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Star Animation Background */
        .stars-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star {
            position: absolute;
            width: 4px;
            height: 4px;
            background: white;
            border-radius: 50%;
            animation: twinkle var(--duration) ease-in-out infinite;
            opacity: 0;
        }

        .star::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 100%;
            height: 100%;
            background: inherit;
            border-radius: 50%;
            transform: translate(-50%, -50%);
            box-shadow: 0 0 10px 2px rgba(255, 255, 255, 0.5);
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0; transform: scale(0.5); }
            50% { opacity: 1; transform: scale(1); }
        }

        /* Star Background */
        .stars-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star-bg {
            position: absolute;
            width: 3px;
            height: 3px;
            background: white;
            border-radius: 50%;
            animation: twinkle var(--duration, 3s) ease-in-out infinite;
            opacity: 0;
        }

        .star-bg::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.9) 0%, transparent 70%);
            border-radius: 50%;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0; transform: scale(0.3); }
            50% { opacity: 1; transform: scale(1); }
        }

        /* Enhanced Text Gradient & Glow */
        .gradient-text {
            background: linear-gradient(135deg, #fff 0%, #a5b4fc 25%, #f472b6 50%, #a5b4fc 75%, #fff 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: gradient-shift 3s linear infinite;
        }

        @keyframes gradient-shift {
            0% { background-position: 0% center; }
            100% { background-position: 200% center; }
        }

        .glow-text {
            text-shadow: 0 0 10px rgba(99, 102, 241, 0.5), 0 0 20px rgba(99, 102, 241, 0.3), 0 0 30px rgba(236, 72, 153, 0.2);
        }

        .glow-text-strong {
            text-shadow: 0 0 5px #fff, 0 0 10px #fff, 0 0 20px #6366f1, 0 0 30px #6366f1, 0 0 40px #ec4899;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(2deg); }
        }

        @keyframes floatMedium {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        @keyframes floatQuick {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        @keyframes shimmer {
            0% { background-position: -200% center; }
            100% { background-position: 200% center; }
        }

        @keyframes glow-pulse {
            0%, 100% { box-shadow: 0 0 20px rgba(99, 102, 241, 0.3), 0 0 40px rgba(236, 72, 153, 0.2); }
            50% { box-shadow: 0 0 30px rgba(99, 102, 241, 0.5), 0 0 60px rgba(236, 72, 153, 0.3); }
        }

        @keyframes gradient-rotate {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Auth Pages */
        .auth-container {
            max-width: 450px;
            margin: 6rem auto;
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-radius: 20px;
            padding: 2.5rem;
            position: relative;
            z-index: 1;
            animation: floatSlow 5s ease-in-out infinite, glow-pulse 3s ease-in-out infinite;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .auth-container::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, #6366f1, #ec4899, #8b5cf6, #06b6d4, #6366f1);
            background-size: 400% 400%;
            border-radius: 22px;
            z-index: -1;
            animation: gradient-rotate 5s linear infinite;
            opacity: 0.7;
        }

        .auth-container::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            border-radius: 20px;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.1), transparent);
            transform: translateX(-100%);
            animation: shimmer 3s infinite;
        }

        .auth-header {
            text-align: center;
            margin-bottom: 2rem;
            position: relative;
        }

        .auth-header h1 {
            font-size: 2.2rem;
            margin-bottom: 0.5rem;
            background: linear-gradient(135deg, #fff 0%, #a5b4fc 50%, #f472b6 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(99, 102, 241, 0.5);
            position: relative;
            display: inline-block;
            animation: glow-pulse 2s ease-in-out infinite;
        }

        .auth-header h1::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: linear-gradient(90deg, #6366f1, #ec4899);
            border-radius: 2px;
            animation: shimmer 2s infinite;
        }

        .auth-header p {
            color: rgba(255, 255, 255, 0.7);
            font-size: 1rem;
            margin-top: 1rem;
            letter-spacing: 0.5px;
        }

        .form-group {
            margin-bottom: 1.5rem;
            position: relative;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: rgba(255, 255, 255, 0.8);
            font-size: 0.875rem;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }

        .form-group label::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, #6366f1, #ec4899);
            transition: width 0.3s ease;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 0.875rem 1.25rem;
            background: rgba(15, 23, 42, 0.8);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            color: var(--light);
            font-size: 1rem;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
        }

        .form-group input::placeholder {
            color: rgba(255, 255, 255, 0.3);
        }

        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: transparent;
            background: rgba(15, 23, 42, 0.9);
            box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.2), 0 0 20px rgba(99, 102, 241, 0.3);
            transform: translateY(-2px);
        }

        .form-group input:focus + label::after,
        .form-group select:focus + label::after {
            width: 100%;
        }

        .form-group select {
            cursor: pointer;
            appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' fill='white' viewBox='0 0 16 16'%3E%3Cpath d='M8 11L3 6h10l-5 5z'/%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 1rem center;
        }

        .auth-switch {
            text-align: center;
            margin-top: 1.5rem;
            color: rgba(255, 255, 255, 0.6);
            font-size: 0.95rem;
        }

        .auth-switch a {
            color: #a5b4fc;
            cursor: pointer;
            text-decoration: none;
            font-weight: 600;
            position: relative;
            transition: all 0.3s ease;
        }

        .auth-switch a::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, #6366f1, #ec4899);
            transition: width 0.3s ease;
        }

        .auth-switch a:hover {
            color: #fff;
            text-shadow: 0 0 10px rgba(165, 180, 252, 0.8);
        }

        .auth-switch a:hover::after {
            width: 100%;
        }

        /* Dashboard */
        .dashboard-header {
            margin-bottom: 2rem;
        }

        .dashboard-header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }

        .dashboard-header p {
            color: var(--gray);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .stat-card {
            background: var(--dark2);
            border-radius: 12px;
            padding: 1.5rem;
            border: 1px solid rgba(255,255,255,0.05);
            animation: floatSlow 5s ease-in-out infinite;
        }

        .stat-card:nth-child(2) { animation-delay: 0.3s; }
        .stat-card:nth-child(3) { animation-delay: 0.6s; }
        .stat-card:nth-child(4) { animation-delay: 0.9s; }

        .stat-card:hover {
            transform: translateY(-5px) scale(1.03);
            box-shadow: 0 12px 35px rgba(99, 102, 241, 0.25);
            animation-play-state: paused;
        }

        .stat-card h3 {
            color: var(--gray);
            font-size: 0.875rem;
            margin-bottom: 0.5rem;
        }

        .stat-card .value {
            font-size: 2rem;
            font-weight: 700;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Category Filter */
        .category-filter {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 0.5rem 1.25rem;
            background: var(--dark2);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 25px;
            color: var(--gray);
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
            animation: floatMedium 3s ease-in-out infinite;
        }

        .filter-btn:hover, .filter-btn.active {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(99, 102, 241, 0.4);
        }

        .filter-btn:nth-child(2) { animation-delay: 0s; }
        .filter-btn:nth-child(3) { animation-delay: 0.2s; }
        .filter-btn:nth-child(4) { animation-delay: 0.4s; }
        .filter-btn:nth-child(5) { animation-delay: 0.6s; }
        .filter-btn:nth-child(6) { animation-delay: 0.8s; }

        /* Challenge Cards */
        .challenges-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 1.5rem;
        }

        .challenge-card {
            background: var(--dark2);
            border-radius: 12px;
            padding: 1.5rem;
            border: 1px solid rgba(255,255,255,0.05);
            transition: all 0.3s;
            cursor: pointer;
            animation: floatMedium 4s ease-in-out infinite;
        }

        .challenge-card:nth-child(2n) { animation-delay: 0.5s; }
        .challenge-card:nth-child(3n) { animation-delay: 1s; }
        .challenge-card:nth-child(4n) { animation-delay: 1.5s; }

        .challenge-card:hover {
            transform: translateY(-8px) scale(1.02);
            border-color: var(--primary);
            box-shadow: 0 15px 40px rgba(99, 102, 241, 0.3), 0 0 20px rgba(236, 72, 153, 0.2);
            animation-play-state: paused;
        }

        .challenge-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 1rem;
        }

        .challenge-title {
            font-size: 1.25rem;
            font-weight: 600;
        }

        .challenge-category {
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
        }

        .category-html { background: #e34c26; color: white; }
        .category-css { background: #264de4; color: white; }
        .category-javascript { background: #f7df1e; color: black; }
        .category-react { background: #61dafb; color: black; }

        .challenge-description {
            color: var(--gray);
            margin-bottom: 1rem;
            line-height: 1.6;
        }

        .challenge-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 1rem;
            border-top: 1px solid rgba(255,255,255,0.05);
        }

        .difficulty {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .difficulty-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
        }

        .difficulty-easy .difficulty-dot { background: var(--success); }
        .difficulty-medium .difficulty-dot { background: var(--warning); }
        .difficulty-hard .difficulty-dot { background: var(--danger); }

        .challenge-points {
            background: linear-gradient(135deg, var(--gold), #f59e0b);
            color: var(--dark);
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.875rem;
        }

        .completed-badge {
            background: var(--success);
            color: white;
            padding: 0.25rem 0.5rem;
            border-radius: 4px;
            font-size: 0.75rem;
        }

        /* Challenge Detail Page */
        .challenge-detail {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
        }

        @media (max-width: 1024px) {
            .challenge-detail {
                grid-template-columns: 1fr;
            }
        }

        .challenge-info-panel {
            background: var(--dark2);
            border-radius: 12px;
            padding: 1.5rem;
        }

        .challenge-info-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .challenge-info-title {
            font-size: 1.75rem;
        }

        .challenge-full-description {
            color: var(--gray);
            line-height: 1.8;
            margin-bottom: 1.5rem;
        }

        .test-cases {
            background: var(--dark);
            border-radius: 8px;
            padding: 1rem;
            margin-bottom: 1rem;
        }

        .test-case {
            padding: 0.75rem;
            border-left: 3px solid var(--primary);
            margin-bottom: 0.5rem;
            background: rgba(99, 102, 241, 0.1);
        }

        .test-case-label {
            font-weight: 600;
            margin-bottom: 0.25rem;
            font-size: 0.875rem;
        }

        .test-case-content {
            color: var(--gray);
            font-family: monospace;
            font-size: 0.875rem;
        }

        /* Code Editor */
        .code-editor-panel {
            background: var(--dark2);
            border-radius: 12px;
            overflow: hidden;
        }

        .editor-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem;
            background: var(--dark);
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }

        .editor-tabs {
            display: flex;
            gap: 0.5rem;
        }

        .editor-tab {
            padding: 0.5rem 1rem;
            background: transparent;
            border: none;
            color: var(--gray);
            cursor: pointer;
            border-radius: 6px;
            transition: all 0.3s;
        }

        .editor-tab.active {
            background: var(--dark2);
            color: var(--light);
        }

        .code-textarea {
            width: 100%;
            min-height: 400px;
            background: #1e1e1e;
            color: #d4d4d4;
            border: none;
            padding: 1rem;
            font-family: 'Consolas', 'Monaco', monospace;
            font-size: 14px;
            line-height: 1.6;
            resize: vertical;
        }

        .code-textarea:focus {
            outline: none;
        }

        .editor-actions {
            padding: 1rem;
            background: var(--dark);
            display: flex;
            gap: 1rem;
            justify-content: flex-end;
        }

        /* Output Panel */
        .output-panel {
            margin-top: 1rem;
            background: var(--dark);
            border-radius: 8px;
            overflow: hidden;
        }

        .output-header {
            padding: 0.75rem 1rem;
            background: var(--dark2);
            font-weight: 600;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .output-content {
            padding: 1rem;
            font-family: monospace;
            white-space: pre-wrap;
        }

        .output-success {
            border-left: 4px solid var(--success);
            background: rgba(16, 185, 129, 0.1);
        }

        .output-error {
            border-left: 4px solid var(--danger);
            background: rgba(239, 68, 68, 0.1);
            color: var(--danger);
        }

        /* Progress Page */
        .progress-header {
            margin-bottom: 2rem;
        }

        .progress-header h1 {
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        .progress-chart {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .progress-category {
            background: var(--dark2);
            border-radius: 12px;
            padding: 1.5rem;
            text-align: center;
            animation: floatMedium 4.5s ease-in-out infinite;
        }

        .progress-category:nth-child(1) { animation-delay: 0s; }
        .progress-category:nth-child(2) { animation-delay: 0.4s; }
        .progress-category:nth-child(3) { animation-delay: 0.8s; }
        .progress-category:nth-child(4) { animation-delay: 1.2s; }

        .progress-category:hover {
            transform: translateY(-6px) scale(1.02);
            box-shadow: 0 10px 30px rgba(99, 102, 241, 0.2);
            animation-play-state: paused;
        }

        .progress-category-icon {
            font-size: 2rem;
            margin-bottom: 1rem;
            animation: floatQuick 2.5s ease-in-out infinite;
        }

        .progress-category:hover .progress-category-icon {
            animation-play-state: paused;
            transform: scale(1.2);
        }

        .progress-category h3 {
            margin-bottom: 0.5rem;
        }

        .progress-bar {
            background: var(--dark);
            height: 8px;
            border-radius: 4px;
            overflow: hidden;
            margin-top: 0.5rem;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.3);
        }

        .progress-fill {
            height: 100%;
            border-radius: 4px;
            transition: width 0.5s ease;
            box-shadow: 0 0 10px currentColor;
        }

        .submissions-list {
            background: var(--dark2);
            border-radius: 12px;
            overflow: hidden;
        }

        .submission-item {
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .submission-item:last-child {
            border-bottom: none;
        }

        .submission-challenge {
            font-weight: 500;
        }

        .submission-date {
            color: var(--gray);
            font-size: 0.875rem;
        }

        .submission-status {
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
        }

        .status-passed {
            background: rgba(16, 185, 129, 0.2);
            color: var(--success);
        }

        .status-failed {
            background: rgba(239, 68, 68, 0.2);
            color: var(--danger);
        }

        .status-pending {
            background: rgba(245, 158, 11, 0.2);
            color: var(--warning);
        }

        /* Leaderboard */
        .leaderboard-table {
            width: 100%;
            background: var(--dark2);
            border-radius: 12px;
            overflow: hidden;
        }

        .leaderboard-table th {
            padding: 1rem;
            text-align: left;
            background: var(--dark);
            color: var(--gray);
            font-weight: 500;
        }

        .leaderboard-table td {
            padding: 1rem;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .leaderboard-table tr:last-child td {
            border-bottom: none;
        }

        .leaderboard-rank {
            font-weight: 700;
            font-size: 1.25rem;
        }

        .rank-gold { color: var(--gold); }
        .rank-silver { color: var(--silver); }
        .rank-bronze { color: var(--bronze); }

        .leaderboard-user {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .leaderboard-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
        }

        .leaderboard-points {
            font-weight: 600;
            color: var(--gold);
        }

        /* Toast Notifications */
        .toast-container {
            position: fixed;
            top: 5rem;
            right: 2rem;
            z-index: 9999;
        }

        .toast {
            background: var(--dark2);
            padding: 1rem 1.5rem;
            border-radius: 8px;
            margin-bottom: 0.5rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            animation: slideIn 0.3s ease;
            border-left: 4px solid var(--primary);
        }

        .toast.success { border-left-color: var(--success); }
        .toast.error { border-left-color: var(--danger); }
        .toast.warning { border-left-color: var(--warning); }

        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        /* Loading */
        .loading {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 50vh;
        }

        .spinner {
            width: 50px;
            height: 50px;
            border: 3px solid var(--dark2);
            border-top-color: var(--primary);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.7);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9998;
            display: none;
        }

        .modal-overlay.active {
            display: flex;
        }

        .modal {
            background: var(--dark2);
            border-radius: 16px;
            padding: 2rem;
            max-width: 500px;
            width: 90%;
            animation: scaleIn 0.3s ease;
        }

        @keyframes scaleIn {
            from { transform: scale(0.9); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        .modal h2 {
            margin-bottom: 1rem;
        }

        .modal-actions {
            display: flex;
            gap: 1rem;
            justify-content: flex-end;
            margin-top: 1.5rem;
        }

        /* Back Button */
        .back-btn {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--gray);
            cursor: pointer;
            margin-bottom: 1rem;
            transition: all 0.3s;
        }

        .back-btn:hover {
            color: var(--primary);
            transform: translateX(-5px);
        }

        /* Leaderboard table rows animation */
        .leaderboard-table tbody tr {
            animation: floatQuick 4s ease-in-out infinite;
        }

        .leaderboard-table tbody tr:nth-child(2n) {
            animation-delay: 0.3s;
        }

        .leaderboard-table tbody tr:nth-child(3n) {
            animation-delay: 0.6s;
        }

        .leaderboard-table tbody tr:hover {
            animation-play-state: paused;
            background: rgba(99, 102, 241, 0.1);
            transform: scale(1.01);
        }

        /* Submission items */
        .submission-item {
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            animation: floatQuick 4s ease-in-out infinite;
            transition: all 0.3s;
        }

        .submission-item:nth-child(2n) { animation-delay: 0.2s; }
        .submission-item:nth-child(3n) { animation-delay: 0.4s; }
        .submission-item:nth-child(4n) { animation-delay: 0.6s; }

        .submission-item:hover {
            background: rgba(99, 102, 241, 0.1);
            transform: translateX(5px);
            animation-play-state: paused;
        }

        /* Modal animation */
        .modal {
            background: var(--dark2);
            border-radius: 16px;
            padding: 2rem;
            max-width: 500px;
            width: 90%;
            animation: floatMedium 3s ease-in-out infinite, scaleIn 0.3s ease;
        }
    </style>
</head>
<body>
    <!-- Star Animation Background -->
    <div class="stars-bg" id="starsBg"></div>

    <!-- Navigation -->
    <nav class="navbar" id="navbar" style="
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 5%;
    background: rgba(15, 23, 42, 0.85); /* Dark Glass Effect */
    backdrop-filter: blur(15px);
    -webkit-backdrop-filter: blur(15px);
    border-bottom: 1px solid rgba(99, 102, 241, 0.3);
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
    transition: all 0.4s ease;">

    <div class="logo" style="
        display: flex;
        align-items: center;
        gap: 12px;
        font-family: 'Poppins', sans-serif;
        font-size: 1.6rem;
        font-weight: 800;
        color: #fff;
        cursor: pointer;
        letter-spacing: 1px;">
        
        <i class="fas fa-code glow-text-strong" style="
            background: linear-gradient(135deg, #6366f1, #ec4899);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-size: 1.8rem;
            filter: drop-shadow(0 0 15px rgba(99, 102, 241, 0.9));
            animation: pulse 2s infinite;"></i>
        
        <span class="gradient-text glow-text" style="
            font-weight: 900;">
            Code Hub
        </span>
    </div>

    <div class="nav-links" id="navLinks" style="
        display: flex;
        gap: 25px;
        align-items: center;">
        
        <style>
            @keyframes pulse {
                0% { transform: scale(1); filter: drop-shadow(0 0 5px #6366f1); }
                50% { transform: scale(1.1); filter: drop-shadow(0 0 15px #ec4899); }
                100% { transform: scale(1); filter: drop-shadow(0 0 5px #6366f1); }
            }

            .nav-links a {
                color: rgba(255, 255, 255, 0.8) !important;
                text-decoration: none !important;
                font-family: 'Inter', sans-serif;
                font-weight: 500;
                font-size: 1rem;
                padding: 8px 15px;
                border-radius: 8px;
                transition: all 0.3s ease-in-out;
                position: relative;
            }

            .nav-links a:hover {
                color: #fff !important;
                background: rgba(99, 102, 241, 0.15);
                transform: translateY(-2px);
            }

            .nav-links a::after {
                content: '';
                position: absolute;
                bottom: 0;
                left: 50%;
                width: 0;
                height: 2px;
                background: linear-gradient(90deg, #6366f1, #ec4899);
                transition: all 0.3s ease;
                transform: translateX(-50%);
            }

            .nav-links a:hover::after {
                width: 80%;
            }
        </style>
        
        </div>
</nav>

    <!-- Toast Container -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- Auth Page - Login -->
    <div class="page" id="loginPage">
        <div class="auth-container">
            <div class="auth-header">
                <h1>Welcome Back</h1>
                <p>Sign in to continue coding</p>
            </div>
            <form id="loginForm">
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="loginEmail" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="loginPassword" placeholder="Enter your password" required>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">
                    <i class="fas fa-sign-in-alt"></i> Sign In
                </button>
            </form>
            <div class="auth-switch">
                Don't have an account? <a onclick="showPage('register')">Register here</a>
            </div>
        </div>
    </div>

    <!-- Auth Page - Register -->
    <div class="page" id="registerPage">
        <div class="auth-container">
            <div class="auth-header">
                <h1>Create Account</h1>
                <p>Join the coding challenge community</p>
            </div>
            <form id="registerForm">
                <div class="form-group">
                    <label>Username</label>
                    <input type="text" id="registerUsername" placeholder="Choose a username" required>
                </div>
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="registerEmail" placeholder="Enter your email" required>
                </div>
                <div class="form-group">
                    <label>Role</label>
                    <select id="registerRole">
                        <option value="student">Student</option>
                        <option value="instructor">Instructor</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="registerPassword" placeholder="Create a password" required>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">
                    <i class="fas fa-user-plus"></i> Register
                </button>
            </form>
            <div class="auth-switch">
                Already have an account? <a onclick="showPage('login')">Login here</a>
            </div>
        </div>
    </div>

    <!-- Dashboard Page -->
    <div class="page" id="dashboardPage">
        <div class="container">
            <div class="dashboard-header">
                <h1>Dashboard</h1>
                <p>Welcome back! Ready to tackle some challenges?</p>
            </div>

            <div class="stats-grid">
                <div class="stat-card">
                    <h3>Total Points</h3>
                    <div class="value" id="totalPoints">0</div>
                </div>
                <div class="stat-card">
                    <h3>Challenges Completed</h3>
                    <div class="value" id="completedCount">0</div>
                </div>
                <div class="stat-card">
                    <h3>Submissions</h3>
                    <div class="value" id="submissionCount">0</div>
                </div>
                <div class="stat-card">
                    <h3>Rank</h3>
                    <div class="value" id="userRank">-</div>
                </div>
            </div>

            <div class="category-filter">
                <button class="filter-btn active" data-category="all" onclick="filterChallenges('all')">
                    <i class="fas fa-th"></i> All
                </button>
                <button class="filter-btn" data-category="html" onclick="filterChallenges('html')">
                    <i class="fab fa-html5"></i> HTML
                </button>
                <button class="filter-btn" data-category="css" onclick="filterChallenges('css')">
                    <i class="fab fa-css3-alt"></i> CSS
                </button>
                <button class="filter-btn" data-category="javascript" onclick="filterChallenges('javascript')">
                    <i class="fab fa-js"></i> JavaScript
                </button>
                <button class="filter-btn" data-category="react" onclick="filterChallenges('react')">
                    <i class="fab fa-react"></i> React
                </button>
            </div>

            <div class="challenges-grid" id="challengesGrid">
                <!-- Dynamic challenge cards -->
            </div>
        </div>
    </div>

    <!-- Challenge Detail Page -->
    <div class="page" id="challengePage">
        <div class="container">
            <div class="back-btn" onclick="showPage('dashboard')">
                <i class="fas fa-arrow-left"></i> Back to Challenges
            </div>

            <div class="challenge-detail">
                <div class="challenge-info-panel">
                    <div class="challenge-info-header">
                        <h1 class="challenge-info-title" id="challengeTitle">Challenge Title</h1>
                        <span class="challenge-category" id="challengeCategory">Category</span>
                    </div>

                    <div class="challenge-full-description" id="challengeDescription">
                        Description goes here...
                    </div>

                    <div class="challenge-meta" style="margin-bottom: 1.5rem;">
                        <div class="difficulty" id="challengeDifficulty">
                            <span class="difficulty-dot"></span>
                            <span>Difficulty</span>
                        </div>
                        <span class="challenge-points" id="challengePoints">10 pts</span>
                    </div>

                    <h3 style="margin-bottom: 1rem;">Test Cases</h3>
                    <div id="testCases">
                        <!-- Dynamic test cases -->
                    </div>
                </div>

                <div class="code-editor-panel">
                    <div class="editor-header">
                        <div class="editor-tabs">
                            <button class="editor-tab active" id="codeTab" onclick="switchTab('code')">
                                <i class="fas fa-code"></i> Code
                            </button>
                        </div>
                        <span id="currentLanguage">JavaScript</span>
                    </div>

                    <textarea class="code-textarea" id="codeEditor" spellcheck="false"></textarea>

                    <div class="editor-actions">
                        <button class="btn btn-secondary" onclick="resetCode()">
                            <i class="fas fa-undo"></i> Reset
                        </button>
                        <button class="btn btn-success" onclick="submitCode()">
                            <i class="fas fa-paper-plane"></i> Submit Code
                        </button>
                    </div>

                    <div class="output-panel" id="outputPanel" style="display: none;">
                        <div class="output-header">
                            <span>Output</span>
                            <span id="outputStatus"></span>
                        </div>
                        <div class="output-content" id="outputContent"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Progress Page -->
    <div class="page" id="progressPage">
        <div class="container">
            <div class="progress-header">
                <h1>Your Progress</h1>
                <p>Track your coding journey</p>
            </div>

            <div class="progress-chart">
                <div class="progress-category">
                    <div class="progress-category-icon" style="color: #e34c26;">
                        <i class="fab fa-html5"></i>
                    </div>
                    <h3>HTML</h3>
                    <div id="htmlProgress">0/10 completed</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="htmlFill" style="width: 0%; background: #e34c26;"></div>
                    </div>
                </div>
                <div class="progress-category">
                    <div class="progress-category-icon" style="color: #264de4;">
                        <i class="fab fa-css3-alt"></i>
                    </div>
                    <h3>CSS</h3>
                    <div id="cssProgress">0/10 completed</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="cssFill" style="width: 0%; background: #264de4;"></div>
                    </div>
                </div>
                <div class="progress-category">
                    <div class="progress-category-icon" style="color: #f7df1e;">
                        <i class="fab fa-js"></i>
                    </div>
                    <h3>JavaScript</h3>
                    <div id="jsProgress">0/20 completed</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="jsFill" style="width: 0%; background: #f7df1e;"></div>
                    </div>
                </div>
                <div class="progress-category">
                    <div class="progress-category-icon" style="color: #61dafb;">
                        <i class="fab fa-react"></i>
                    </div>
                    <h3>React</h3>
                    <div id="reactProgress">0/20 completed</div>
                    <div class="progress-bar">
                        <div class="progress-fill" id="reactFill" style="width: 0%; background: #61dafb;"></div>
                    </div>
                </div>
            </div>

            <h2 style="margin-bottom: 1rem;">Recent Submissions</h2>
            <div class="submissions-list" id="submissionsList">
                <!-- Dynamic submissions -->
            </div>
        </div>
    </div>

    <!-- Leaderboard Page -->
    <div class="page" id="leaderboardPage">
        <div class="container">
            <div class="dashboard-header">
                <h1>Leaderboard</h1>
                <p>Top performers in our community</p>
            </div>

            <table class="leaderboard-table">
                <thead>
                    <tr>
                        <th style="width: 80px;">Rank</th>
                        <th>User</th>
                        <th>Role</th>
                        <th style="width: 120px; text-align: right;">Points</th>
                    </tr>
                </thead>
                <tbody id="leaderboardBody">
                    <!-- Dynamic leaderboard -->
                </tbody>
            </table>
        </div>
    </div>

    <script>
        // ==================== DATA STORE (Simulated Backend) ====================
        const DataStore = {
            // Initialize data from localStorage or use defaults
            init() {
                if (!localStorage.getItem('cch_users')) {
                    localStorage.setItem('cch_users', JSON.stringify([]));
                }
                if (!localStorage.getItem('cch_submissions')) {
                    localStorage.setItem('cch_submissions', JSON.stringify([]));
                }
                if (!localStorage.getItem('cch_currentUser')) {
                    localStorage.setItem('cch_currentUser', null);
                }
            },

            getUsers() {
                return JSON.parse(localStorage.getItem('cch_users') || '[]');
            },

            saveUser(user) {
                const users = this.getUsers();
                users.push(user);
                localStorage.setItem('cch_users', JSON.stringify(users));
            },

            updateUser(updatedUser) {
                const users = this.getUsers();
                const index = users.findIndex(u => u.id === updatedUser.id);
                if (index !== -1) {
                    users[index] = updatedUser;
                    localStorage.setItem('cch_users', JSON.stringify(users));
                }
            },

            getSubmissions() {
                return JSON.parse(localStorage.getItem('cch_submissions') || '[]');
            },

            saveSubmission(submission) {
                const submissions = this.getSubmissions();
                submissions.push(submission);
                localStorage.setItem('cch_submissions', JSON.stringify(submissions));
            },

            getCurrentUser() {
                const userId = localStorage.getItem('cch_currentUser');
                if (!userId) return null;
                return this.getUsers().find(u => u.id === parseInt(userId));
            },

            setCurrentUser(user) {
                localStorage.setItem('cch_currentUser', user ? user.id : null);
            },

            getLeaderboard() {
                return this.getUsers().sort((a, b) => b.points - a.points);
            }
        };

        // ==================== CHALLENGES DATA ====================
        const challenges = [
            // HTML Challenges
            {
                id: 1,
                title: "Create Your First Heading",
                description: "Create an h1 element with the text 'Hello World' to complete this challenge.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Write your HTML code below -->\n<h1>Hello World</h1>",
                solution: "<h1>Hello World</h1>",
                testCases: [
                    { label: "Contains h1 element", test: "code.includes('<h1')" },
                    { label: "Contains 'Hello World' text", test: "code.includes('Hello World')" }
                ],
                language: "html"
            },
            {
                id: 2,
                title: "Build a Simple Link",
                description: "Create an anchor tag that links to 'https://www.example.com' with the text 'Click Here'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create a link below -->\n<a href=\"https://www.example.com\">Click Here</a>",
                solution: '<a href="https://www.example.com">Click Here</a>',
                testCases: [
                    { label: "Contains anchor tag", test: "code.includes('<a')" },
                    { label: "Has correct href", test: "code.includes('https://www.example.com')" }
                ],
                language: "html"
            },
            {
                id: 3,
                title: "Create an Ordered List",
                description: "Create an ordered list with three items: 'Item 1', 'Item 2', 'Item 3'.",
                category: "html",
                difficulty: "medium",
                points: 15,
                starterCode: "<!-- Create an ordered list below -->\n<ol>\n  <li>Item 1</li>\n  <li>Item 2</li>\n  <li>Item 3</li>\n</ol>",
                solution: '<ol>\n  <li>Item 1</li>\n  <li>Item 2</li>\n  <li>Item 3</li>\n</ol>',
                testCases: [
                    { label: "Contains ol tag", test: "code.includes('<ol>')" },
                    { label: "Has three list items", test: "code.match(/<li>/g).length >= 3" }
                ],
                language: "html"
            },
            // CSS Challenges
            {
                id: 4,
                title: "Style a Heading",
                description: "Add CSS to make the h1 element red and center-aligned.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  /* Add your CSS here */\n  \n</style>\n<h1>Styled Heading</h1>",
                solution: "<style>\n  h1 {\n    color: red;\n    text-align: center;\n  }\n</style>\n<h1>Styled Heading</h1>",
                testCases: [
                    { label: "Contains color property", test: "code.includes('color:') || code.includes('color :')" },
                    { label: "Contains text-align center", test: "code.includes('text-align: center') || code.includes('text-align:center')" }
                ],
                language: "css"
            },
            {
                id: 5,
                title: "Create a Button Style",
                description: "Style a button with: blue background, white text, rounded corners (5px), and padding (10px 20px).",
                category: "css",
                difficulty: "medium",
                points: 15,
                starterCode: "<style>\n  /* Style the button */\n  \n</style>\n<button>Click Me</button>",
                solution: "<style>\n  button {\n    background-color: blue;\n    color: white;\n    border-radius: 5px;\n    padding: 10px 20px;\n  }\n</style>\n<button>Click Me</button>",
                testCases: [
                    { label: "Has background color", test: "code.includes('background')" },
                    { label: "Has border radius", test: "code.includes('border-radius')" }
                ],
                language: "css"
            },
            {
                id: 6,
                title: "Build a Flex Container",
                description: "Create a flex container that centers items both horizontally and vertically.",
                category: "css",
                difficulty: "hard",
                points: 20,
                starterCode: "<style>\n  .container {\n    /* Add flex properties */\n    \n  }\n</style>\n<div class=\"container\">\n  <div>Item 1</div>\n  <div>Item 2</div>\n</div>",
                solution: "<style>\n  .container {\n    display: flex;\n    justify-content: center;\n    align-items: center;\n  }\n</style>\n<div class=\"container\">\n  <div>Item 1</div>\n  <div>Item 2</div>\n</div>",
                testCases: [
                    { label: "Has display flex", test: "code.includes('display: flex')" },
                    { label: "Has justify-content", test: "code.includes('justify-content:')" },
                    { label: "Has align-items", test: "code.includes('align-items:')" }
                ],
                language: "css"
            },
            // JavaScript Challenges
            {
                id: 7,
                title: "Hello Function",
                description: "Write a function called 'greet' that returns the string 'Hello, World!'.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function greet() {\n  // Return the greeting\n  return \"Hello, World!\";\n}",
                solution: "function greet() {\n  return \"Hello, World!\";\n}",
                testCases: [
                    { label: "Function returns correct string", test: "greet() === 'Hello, World!'" }
                ],
                language: "javascript"
            },
            {
                id: 8,
                title: "Sum Two Numbers",
                description: "Write a function called 'add' that takes two parameters and returns their sum.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function add(a, b) {\n  // Return the sum\n  \n}",
                solution: "function add(a, b) {\n  return a + b;\n}",
                testCases: [
                    { label: "add(2, 3) returns 5", test: "add(2, 3) === 5" },
                    { label: "add(-1, 1) returns 0", test: "add(-1, 1) === 0" }
                ],
                language: "javascript"
            },
            {
                id: 9,
                title: "Find Maximum",
                description: "Write a function called 'findMax' that returns the largest number in an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function findMax(arr) {\n  // Find and return the maximum\n  \n}",
                solution: "function findMax(arr) {\n  return Math.max(...arr);\n}",
                testCases: [
                    { label: "findMax([1, 5, 3]) returns 5", test: "findMax([1, 5, 3]) === 5" },
                    { label: "findMax([-1, -5, -3]) returns -1", test: "findMax([-1, -5, -3]) === -1" }
                ],
                language: "javascript"
            },
            {
                id: 10,
                title: "Palindrome Checker",
                description: "Write a function called 'isPalindrome' that checks if a string is a palindrome (ignoring case).",
                category: "javascript",
                difficulty: "hard",
                points: 20,
                starterCode: "function isPalindrome(str) {\n  // Check if string is palindrome\n  \n}",
                solution: "function isPalindrome(str) {\n  const reversed = str.toLowerCase().split('').reverse().join('');\n  return str.toLowerCase() === reversed;\n}",
                testCases: [
                    { label: "isPalindrome('racecar') returns true", test: "isPalindrome('racecar') === true" },
                    { label: "isPalindrome('hello') returns false", test: "isPalindrome('hello') === false" }
                ],
                language: "javascript"
            },
            // React Challenges
            {
                id: 11,
                title: "Create a Simple Component",
                description: "Create a React component called 'Hello' that renders 'Hello, React!'.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Hello() {\n  // Return JSX\n  \n}",
                solution: "function Hello() {\n  return <h1>Hello, React!</h1>;\n}",
                testCases: [
                    { label: "Returns JSX", test: "code.includes('return')" },
                    { label: "Contains Hello text", test: "code.includes('Hello')" }
                ],
                language: "javascript"
            },
            {
                id: 12,
                title: "Props and State",
                description: "Create a component that accepts a 'name' prop and displays 'Hello, {name}!'.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Greeting({ name }) {\n  // Return JSX using the name prop\n  \n}",
                solution: "function Greeting({ name }) {\n  return <h1>Hello, {name}!</h1>;\n}",
                testCases: [
                    { label: "Uses name prop", test: "code.includes('name')" },
                    { label: "Renders greeting", test: "code.includes('Hello')" }
                ],
                language: "javascript"
            },
            {
                id: 13,
                title: "Counter Component",
                description: "Create a counter component with state that increments when clicked.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Counter() {\n  // Use useState to create counter\n  // Add a button that increments\n  \n}",
                solution: "function Counter() {\n  const [count, setCount] = React.useState(0);\n  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;\n}",
                testCases: [
                    { label: "Uses useState", test: "code.includes('useState')" },
                    { label: "Has onClick handler", test: "code.includes('onClick')" }
                ],
                language: "javascript"
            },
            // Additional HTML Challenges (14-23)
            {
                id: 14,
                title: "Create an Image",
                description: "Create an img tag with src set to 'photo.jpg' and alt text 'My Photo'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create an image below -->\n",
                solution: '<img src="photo.jpg" alt="My Photo">',
                testCases: [
                    { label: "Contains img tag", test: "code.includes('<img')" },
                    { label: "Has src attribute", test: "code.includes('src=')" }
                ],
                language: "html"
            },
            {
                id: 15,
                title: "Create a Div",
                description: "Create a div with class 'container'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create a div below -->\n",
                solution: '<div class="container"></div>',
                testCases: [
                    { label: "Contains div tag", test: "code.includes('<div')" },
                    { label: "Has container class", test: "code.includes('container')" }
                ],
                language: "html"
            },
            {
                id: 16,
                title: "Create a Span",
                description: "Create a span element with text 'Hello'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create a span below -->\n",
                solution: '<span>Hello</span>',
                testCases: [
                    { label: "Contains span tag", test: "code.includes('<span')" },
                    { label: "Contains Hello text", test: "code.includes('Hello')" }
                ],
                language: "html"
            },
            {
                id: 17,
                title: "Create an Unordered List",
                description: "Create an unordered list with three items: 'Apple', 'Banana', 'Orange'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create an unordered list below -->\n",
                solution: '<ul>\n  <li>Apple</li>\n  <li>Banana</li>\n  <li>Orange</li>\n</ul>',
                testCases: [
                    { label: "Contains ul tag", test: "code.includes('<ul>')" },
                    { label: "Has three list items", test: "code.match(/<li>/g).length >= 3" }
                ],
                language: "html"
            },
            {
                id: 18,
                title: "Create a Table",
                description: "Create a table with one row and two columns containing 'Name' and 'Age'.",
                category: "html",
                difficulty: "medium",
                points: 15,
                starterCode: "<!-- Create a table below -->\n",
                solution: '<table>\n  <tr>\n    <td>Name</td>\n    <td>Age</td>\n  </tr>\n</table>',
                testCases: [
                    { label: "Contains table tag", test: "code.includes('<table>')" },
                    { label: "Has tr tag", test: "code.includes('<tr>')" }
                ],
                language: "html"
            },
            {
                id: 19,
                title: "Create a Form",
                description: "Create a form with method 'post' and action '/submit'.",
                category: "html",
                difficulty: "medium",
                points: 15,
                starterCode: "<!-- Create a form below -->\n",
                solution: '<form method="post" action="/submit"></form>',
                testCases: [
                    { label: "Contains form tag", test: "code.includes('<form')" },
                    { label: "Has post method", test: "code.includes('method=\"post\"')" }
                ],
                language: "html"
            },
            {
                id: 20,
                title: "Create an Input Field",
                description: "Create an input field with type 'text' and placeholder 'Enter name'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create an input below -->\n",
                solution: '<input type="text" placeholder="Enter name">',
                testCases: [
                    { label: "Contains input tag", test: "code.includes('<input')" },
                    { label: "Has text type", test: "code.includes('type=\"text\"')" }
                ],
                language: "html"
            },
            {
                id: 21,
                title: "Create a Button",
                description: "Create a button with text 'Click Me'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create a button below -->\n",
                solution: '<button>Click Me</button>',
                testCases: [
                    { label: "Contains button tag", test: "code.includes('<button')" },
                    { label: "Has Click Me text", test: "code.includes('Click Me')" }
                ],
                language: "html"
            },
            {
                id: 22,
                title: "Create a Paragraph",
                description: "Create a paragraph with text 'This is a paragraph'.",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create a paragraph below -->\n",
                solution: '<p>This is a paragraph</p>',
                testCases: [
                    { label: "Contains p tag", test: "code.includes('<p>')" },
                    { label: "Contains paragraph text", test: "code.includes('This is a paragraph')" }
                ],
                language: "html"
            },
            {
                id: 23,
                title: "Create a Horizontal Rule",
                description: "Create a horizontal rule (hr tag).",
                category: "html",
                difficulty: "easy",
                points: 10,
                starterCode: "<!-- Create a horizontal rule below -->\n",
                solution: '<hr>',
                testCases: [
                    { label: "Contains hr tag", test: "code.includes('<hr>')" }
                ],
                language: "html"
            },
            // Additional CSS Challenges (24-33)
            {
                id: 24,
                title: "Change Background Color",
                description: "Set the body background color to light blue (#87CEEB).",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  body {\n    \n  }\n</style>",
                solution: "<style>\n  body {\n    background-color: #87CEEB;\n  }\n</style>",
                testCases: [
                    { label: "Has background-color", test: "code.includes('background-color:')" }
                ],
                language: "css"
            },
            {
                id: 25,
                title: "Change Font Size",
                description: "Set the paragraph font size to 18px.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  p {\n    \n  }\n</style>\n<p>Hello</p>",
                solution: "<style>\n  p {\n    font-size: 18px;\n  }\n</style>\n<p>Hello</p>",
                testCases: [
                    { label: "Has font-size", test: "code.includes('font-size:')" }
                ],
                language: "css"
            },
            {
                id: 26,
                title: "Add Border",
                description: "Add a 1px solid black border to all div elements.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  div {\n    \n  }\n</style>\n<div>Content</div>",
                solution: "<style>\n  div {\n    border: 1px solid black;\n  }\n</style>\n<div>Content</div>",
                testCases: [
                    { label: "Has border property", test: "code.includes('border:')" }
                ],
                language: "css"
            },
            {
                id: 27,
                title: "Set Font Family",
                description: "Set the font family to Arial for all paragraphs.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  p {\n    \n  }\n</style>\n<p>Text</p>",
                solution: "<style>\n  p {\n    font-family: Arial;\n  }\n</style>\n<p>Text</p>",
                testCases: [
                    { label: "Has font-family", test: "code.includes('font-family:')" }
                ],
                language: "css"
            },
            {
                id: 28,
                title: "Add Margin",
                description: "Add 20px margin to all sides of the container class.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  .container {\n    \n  }\n</style>\n<div class=\"container\">Content</div>",
                solution: "<style>\n  .container {\n    margin: 20px;\n  }\n</style>\n<div class=\"container\">Content</div>",
                testCases: [
                    { label: "Has margin property", test: "code.includes('margin:')" }
                ],
                language: "css"
            },
            {
                id: 29,
                title: "Add Padding",
                description: "Add 15px padding to the box class.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  .box {\n    \n  }\n</style>\n<div class=\"box\">Content</div>",
                solution: "<style>\n  .box {\n    padding: 15px;\n  }\n</style>\n<div class=\"box\">Content</div>",
                testCases: [
                    { label: "Has padding property", test: "code.includes('padding:')" }
                ],
                language: "css"
            },
            {
                id: 30,
                title: "Create Grid Layout",
                description: "Create a CSS grid with 3 columns of equal width.",
                category: "css",
                difficulty: "medium",
                points: 15,
                starterCode: "<style>\n  .grid {\n    \n  }\n</style>\n<div class=\"grid\">\n  <div>1</div>\n  <div>2</div>\n  <div>3</div>\n</div>",
                solution: "<style>\n  .grid {\n    display: grid;\n    grid-template-columns: 1fr 1fr 1fr;\n  }\n</style>\n<div class=\"grid\">\n  <div>1</div>\n  <div>2</div>\n  <div>3</div>\n</div>",
                testCases: [
                    { label: "Has display grid", test: "code.includes('display: grid')" },
                    { label: "Has grid-template-columns", test: "code.includes('grid-template-columns:')" }
                ],
                language: "css"
            },
            {
                id: 31,
                title: "Add Box Shadow",
                description: "Add a box shadow with 5px blur and gray color to the card class.",
                category: "css",
                difficulty: "medium",
                points: 15,
                starterCode: "<style>\n  .card {\n    \n  }\n</style>\n<div class=\"card\">Content</div>",
                solution: "<style>\n  .card {\n    box-shadow: 0 0 5px gray;\n  }\n</style>\n<div class=\"card\">Content</div>",
                testCases: [
                    { label: "Has box-shadow", test: "code.includes('box-shadow:')" }
                ],
                language: "css"
            },
            {
                id: 32,
                title: "Make Text Bold",
                description: "Make all h1 elements bold using font-weight.",
                category: "css",
                difficulty: "easy",
                points: 10,
                starterCode: "<style>\n  h1 {\n    \n  }\n</style>\n<h1>Title</h1>",
                solution: "<style>\n  h1 {\n    font-weight: bold;\n  }\n</style>\n<h1>Title</h1>",
                testCases: [
                    { label: "Has font-weight", test: "code.includes('font-weight:')" }
                ],
                language: "css"
            },
            {
                id: 33,
                title: "Create Relative Positioning",
                description: "Position an element relatively with top offset of 10px.",
                category: "css",
                difficulty: "medium",
                points: 15,
                starterCode: "<style>\n  .item {\n    \n  }\n</style>\n<div class=\"item\">Item</div>",
                solution: "<style>\n  .item {\n    position: relative;\n    top: 10px;\n  }\n</style>\n<div class=\"item\">Item</div>",
                testCases: [
                    { label: "Has position relative", test: "code.includes('position: relative')" },
                    { label: "Has top property", test: "code.includes('top:')" }
                ],
                language: "css"
            },
            // Additional JavaScript Challenges (34-53)
            {
                id: 34,
                title: "Multiply Two Numbers",
                description: "Write a function called 'multiply' that takes two parameters and returns their product.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function multiply(a, b) {\n  \n}",
                solution: "function multiply(a, b) {\n  return a * b;\n}",
                testCases: [
                    { label: "multiply(3, 4) returns 12", test: "multiply(3, 4) === 12" },
                    { label: "multiply(5, 2) returns 10", test: "multiply(5, 2) === 10" }
                ],
                language: "javascript"
            },
            {
                id: 35,
                title: "Check Even or Odd",
                description: "Write a function called 'isEven' that returns true if a number is even, false otherwise.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function isEven(num) {\n  \n}",
                solution: "function isEven(num) {\n  return num % 2 === 0;\n}",
                testCases: [
                    { label: "isEven(4) returns true", test: "isEven(4) === true" },
                    { label: "isEven(7) returns false", test: "isEven(7) === false" }
                ],
                language: "javascript"
            },
            {
                id: 36,
                title: "Get Array Length",
                description: "Write a function called 'getLength' that returns the length of an array.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function getLength(arr) {\n  \n}",
                solution: "function getLength(arr) {\n  return arr.length;\n}",
                testCases: [
                    { label: "getLength([1,2,3]) returns 3", test: "getLength([1,2,3]) === 3" },
                    { label: "getLength([]) returns 0", test: "getLength([]) === 0" }
                ],
                language: "javascript"
            },
            {
                id: 37,
                title: "Reverse an Array",
                description: "Write a function called 'reverseArray' that returns a reversed copy of an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function reverseArray(arr) {\n  \n}",
                solution: "function reverseArray(arr) {\n  return arr.slice().reverse();\n}",
                testCases: [
                    { label: "reverseArray([1,2,3]) returns [3,2,1]", test: "JSON.stringify(reverseArray([1,2,3])) === JSON.stringify([3,2,1])" }
                ],
                language: "javascript"
            },
            {
                id: 38,
                title: "Find Minimum",
                description: "Write a function called 'findMin' that returns the smallest number in an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function findMin(arr) {\n  \n}",
                solution: "function findMin(arr) {\n  return Math.min(...arr);\n}",
                testCases: [
                    { label: "findMin([3,1,4]) returns 1", test: "findMin([3,1,4]) === 1" },
                    { label: "findMin([-1,-5,-3]) returns -5", test: "findMin([-1,-5,-3]) === -5" }
                ],
                language: "javascript"
            },
            {
                id: 39,
                title: "Join Array Elements",
                description: "Write a function called 'joinWords' that joins an array of words with a space.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function joinWords(arr) {\n  \n}",
                solution: "function joinWords(arr) {\n  return arr.join(' ');\n}",
                testCases: [
                    { label: "joinWords(['Hello','World']) returns 'Hello World'", test: "joinWords(['Hello','World']) === 'Hello World'" }
                ],
                language: "javascript"
            },
            {
                id: 40,
                title: "Check String Length",
                description: "Write a function called 'getLength' that returns the length of a string.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function getLength(str) {\n  \n}",
                solution: "function getLength(str) {\n  return str.length;\n}",
                testCases: [
                    { label: "getLength('hello') returns 5", test: "getLength('hello') === 5" },
                    { label: "getLength('') returns 0", test: "getLength('') === 0" }
                ],
                language: "javascript"
            },
            {
                id: 41,
                title: "Convert to Uppercase",
                description: "Write a function called 'toUpper' that converts a string to uppercase.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function toUpper(str) {\n  \n}",
                solution: "function toUpper(str) {\n  return str.toUpperCase();\n}",
                testCases: [
                    { label: "toUpper('hello') returns 'HELLO'", test: "toUpper('hello') === 'HELLO'" }
                ],
                language: "javascript"
            },
            {
                id: 42,
                title: "Convert to Lowercase",
                description: "Write a function called 'toLower' that converts a string to lowercase.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function toLower(str) {\n  \n}",
                solution: "function toLower(str) {\n  return str.toLowerCase();\n}",
                testCases: [
                    { label: "toLower('HELLO') returns 'hello'", test: "toLower('HELLO') === 'hello'" }
                ],
                language: "javascript"
            },
            {
                id: 43,
                title: "Get First Element",
                description: "Write a function called 'first' that returns the first element of an array.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function first(arr) {\n  \n}",
                solution: "function first(arr) {\n  return arr[0];\n}",
                testCases: [
                    { label: "first([1,2,3]) returns 1", test: "first([1,2,3]) === 1" }
                ],
                language: "javascript"
            },
            {
                id: 44,
                title: "Get Last Element",
                description: "Write a function called 'last' that returns the last element of an array.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function last(arr) {\n  \n}",
                solution: "function last(arr) {\n  return arr[arr.length - 1];\n}",
                testCases: [
                    { label: "last([1,2,3]) returns 3", test: "last([1,2,3]) === 3" }
                ],
                language: "javascript"
            },
            {
                id: 45,
                title: "Check Array Includes",
                description: "Write a function called 'includes' that checks if an array contains a specific value.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function includes(arr, value) {\n  \n}",
                solution: "function includes(arr, value) {\n  return arr.includes(value);\n}",
                testCases: [
                    { label: "includes([1,2,3], 2) returns true", test: "includes([1,2,3], 2) === true" },
                    { label: "includes([1,2,3], 5) returns false", test: "includes([1,2,3], 5) === false" }
                ],
                language: "javascript"
            },
            {
                id: 46,
                title: "Sum Array",
                description: "Write a function called 'sum' that returns the sum of all numbers in an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function sum(arr) {\n  \n}",
                solution: "function sum(arr) {\n  return arr.reduce((a, b) => a + b, 0);\n}",
                testCases: [
                    { label: "sum([1,2,3]) returns 6", test: "sum([1,2,3]) === 6" },
                    { label: "sum([]) returns 0", test: "sum([]) === 0" }
                ],
                language: "javascript"
            },
            {
                id: 47,
                title: "Filter Even Numbers",
                description: "Write a function called 'filterEven' that returns only even numbers from an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function filterEven(arr) {\n  \n}",
                solution: "function filterEven(arr) {\n  return arr.filter(n => n % 2 === 0);\n}",
                testCases: [
                    { label: "filterEven([1,2,3,4]) returns [2,4]", test: "JSON.stringify(filterEven([1,2,3,4])) === JSON.stringify([2,4])" }
                ],
                language: "javascript"
            },
            {
                id: 48,
                title: "Double Array Values",
                description: "Write a function called 'double' that returns a new array with each value doubled.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function double(arr) {\n  \n}",
                solution: "function double(arr) {\n  return arr.map(n => n * 2);\n}",
                testCases: [
                    { label: "double([1,2,3]) returns [2,4,6]", test: "JSON.stringify(double([1,2,3])) === JSON.stringify([2,4,6])" }
                ],
                language: "javascript"
            },
            {
                id: 49,
                title: "Check Positive Numbers",
                description: "Write a function called 'allPositive' that checks if all numbers in an array are positive.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function allPositive(arr) {\n  \n}",
                solution: "function allPositive(arr) {\n  return arr.every(n => n > 0);\n}",
                testCases: [
                    { label: "allPositive([1,2,3]) returns true", test: "allPositive([1,2,3]) === true" },
                    { label: "allPositive([1,-2,3]) returns false", test: "allPositive([1,-2,3]) === false" }
                ],
                language: "javascript"
            },
            {
                id: 50,
                title: "Count Occurrences",
                description: "Write a function called 'count' that counts occurrences of a value in an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function count(arr, val) {\n  \n}",
                solution: "function count(arr, val) {\n  return arr.filter(x => x === val).length;\n}",
                testCases: [
                    { label: "count([1,2,1,3,1], 1) returns 3", test: "count([1,2,1,3,1], 1) === 3" }
                ],
                language: "javascript"
            },
            {
                id: 51,
                title: "Remove Duplicates",
                description: "Write a function called 'unique' that removes duplicate values from an array.",
                category: "javascript",
                difficulty: "medium",
                points: 15,
                starterCode: "function unique(arr) {\n  \n}",
                solution: "function unique(arr) {\n  return [...new Set(arr)];\n}",
                testCases: [
                    { label: "unique([1,2,2,3]) returns [1,2,3]", test: "JSON.stringify(unique([1,2,2,3])) === JSON.stringify([1,2,3])" }
                ],
                language: "javascript"
            },
            {
                id: 52,
                title: "Flatten Array",
                description: "Write a function called 'flatten' that flattens a nested array one level deep.",
                category: "javascript",
                difficulty: "hard",
                points: 20,
                starterCode: "function flatten(arr) {\n  \n}",
                solution: "function flatten(arr) {\n  return arr.flat();\n}",
                testCases: [
                    { label: "flatten([1,[2,3]]) returns [1,2,3]", test: "JSON.stringify(flatten([1,[2,3]])) === JSON.stringify([1,2,3])" }
                ],
                language: "javascript"
            },
            {
                id: 53,
                title: "Capitalize First Letter",
                description: "Write a function called 'capitalize' that capitalizes the first letter of a string.",
                category: "javascript",
                difficulty: "easy",
                points: 10,
                starterCode: "function capitalize(str) {\n  \n}",
                solution: "function capitalize(str) {\n  return str.charAt(0).toUpperCase() + str.slice(1);\n}",
                testCases: [
                    { label: "capitalize('hello') returns 'Hello'", test: "capitalize('hello') === 'Hello'" }
                ],
                language: "javascript"
            },
            // Additional React Challenges (54-73)
            {
                id: 54,
                title: "Create a Paragraph Component",
                description: "Create a React component called 'Paragraph' that renders a paragraph with text.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Paragraph() {\n  \n}",
                solution: "function Paragraph() {\n  return <p>Hello World</p>;\n}",
                testCases: [
                    { label: "Returns JSX with p tag", test: "code.includes('<p>')" }
                ],
                language: "javascript"
            },
            {
                id: 55,
                title: "Create a Heading Component",
                description: "Create a React component called 'Heading' that renders an h2 element.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Heading() {\n  \n}",
                solution: "function Heading() {\n  return <h2>Title</h2>;\n}",
                testCases: [
                    { label: "Returns JSX with h2 tag", test: "code.includes('<h2>')" }
                ],
                language: "javascript"
            },
            {
                id: 56,
                title: "Display List of Items",
                description: "Create a component that maps through an items array and renders each item.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function ItemList({ items }) {\n  \n}",
                solution: "function ItemList({ items }) {\n  return items.map(item => <li key={item}>{item}</li>);\n}",
                testCases: [
                    { label: "Uses map function", test: "code.includes('.map(')" }
                ],
                language: "javascript"
            },
            {
                id: 57,
                title: "Conditional Rendering",
                description: "Create a component that shows 'Logged In' if isLoggedIn is true, 'Logged Out' otherwise.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Status({ isLoggedIn }) {\n  \n}",
                solution: "function Status({ isLoggedIn }) {\n  return <div>{isLoggedIn ? 'Logged In' : 'Logged Out'}</div>;\n}",
                testCases: [
                    { label: "Uses ternary operator", test: "code.includes('?')" }
                ],
                language: "javascript"
            },
            {
                id: 58,
                title: "Toggle Component",
                description: "Create a component with a boolean state that toggles between true and false when clicked.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Toggle() {\n  const [on, setOn] = React.useState(false);\n  \n}",
                solution: "function Toggle() {\n  const [on, setOn] = React.useState(false);\n  return <button onClick={() => setOn(!on)}>{on ? 'ON' : 'OFF'}</button>;\n}",
                testCases: [
                    { label: "Uses useState", test: "code.includes('useState')" },
                    { label: "Has onClick", test: "code.includes('onClick')" }
                ],
                language: "javascript"
            },
            {
                id: 59,
                title: "Input Component",
                description: "Create a controlled input component that displays the input value.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Input() {\n  const [value, setValue] = React.useState('');\n  \n}",
                solution: "function Input() {\n  const [value, setValue] = React.useState('');\n  return <input value={value} onChange={e => setValue(e.target.value)} />;\n}",
                testCases: [
                    { label: "Has value prop", test: "code.includes('value=')" },
                    { label: "Has onChange", test: "code.includes('onChange')" }
                ],
                language: "javascript"
            },
            {
                id: 60,
                title: "Display Props Data",
                description: "Create a component that displays the 'name' prop in an h1 tag.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function User({ name }) {\n  \n}",
                solution: "function User({ name }) {\n  return <h1>{name}</h1>;\n}",
                testCases: [
                    { label: "Uses name prop", test: "code.includes('name')" },
                    { label: "Returns h1", test: "code.includes('<h1>')" }
                ],
                language: "javascript"
            },
            {
                id: 61,
                title: "List Component with Index",
                description: "Create a component that renders a list using the array index as key.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function List({ items }) {\n  \n}",
                solution: "function List({ items }) {\n  return items.map((item, index) => <div key={index}>{item}</div>);\n}",
                testCases: [
                    { label: "Uses map with index", test: "code.includes('map((item, index)')" }
                ],
                language: "javascript"
            },
            {
                id: 62,
                title: "Multiple State Variables",
                description: "Create a component with two state variables: 'count' and 'name'.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Counter() {\n  const [count, setCount] = React.useState(0);\n  \n}",
                solution: "function Counter() {\n  const [count, setCount] = React.useState(0);\n  const [name, setName] = React.useState('John');\n  return <div>{name}: {count}</div>;\n}",
                testCases: [
                    { label: "Has two useState calls", test: "code.match(/useState/g).length >= 2" }
                ],
                language: "javascript"
            },
            {
                id: 63,
                title: "Style Component with Inline Styles",
                description: "Create a component with inline styles setting color to red and fontSize to 20px.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Styled() {\n  \n}",
                solution: "function Styled() {\n  return <div style={{ color: 'red', fontSize: 20 }}>Text</div>;\n}",
                testCases: [
                    { label: "Has style prop", test: "code.includes('style=')" }
                ],
                language: "javascript"
            },
            {
                id: 64,
                title: "Class Component Basic",
                description: "Create a React class component called 'MyComponent' that renders 'Hello'.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "class MyComponent extends React.Component {\n  \n}",
                solution: "class MyComponent extends React.Component {\n  render() {\n    return <div>Hello</div>;\n  }\n}",
                testCases: [
                    { label: "Extends React.Component", test: "code.includes('extends React.Component')" },
                    { label: "Has render method", test: "code.includes('render()')" }
                ],
                language: "javascript"
            },
            {
                id: 65,
                title: "Fragment Component",
                description: "Create a component using React.Fragment to return multiple elements.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Multi() {\n  \n}",
                solution: "function Multi() {\n  return <React.Fragment><div>One</div><div>Two</div></React.Fragment>;\n}",
                testCases: [
                    { label: "Uses Fragment", test: "code.includes('Fragment')" }
                ],
                language: "javascript"
            },
            {
                id: 66,
                title: "Default Props",
                description: "Create a component with defaultProps setting name to 'Guest'.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Welcome({ name }) {\n  return <h1>Hello, {name}</h1>;\n}\nWelcome.defaultProps = {\n  \n}",
                solution: "function Welcome({ name }) {\n  return <h1>Hello, {name}</h1>;\n}\nWelcome.defaultProps = {\n  name: 'Guest'\n};",
                testCases: [
                    { label: "Has defaultProps", test: "code.includes('defaultProps')" }
                ],
                language: "javascript"
            },
            {
                id: 67,
                title: "Array in State",
                description: "Create a component with an array state and a function to add items.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function TodoList() {\n  const [items, setItems] = React.useState([]);\n  \n}",
                solution: "function TodoList() {\n  const [items, setItems] = React.useState([]);\n  const addItem = () => setItems([...items, 'New']);\n  return <button onClick={addItem}>Add</button>;\n}",
                testCases: [
                    { label: "Uses useState with array", test: "code.includes('useState([])')" }
                ],
                language: "javascript"
            },
            {
                id: 68,
                title: "Object in State",
                description: "Create a component with an object state for user data.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function UserProfile() {\n  const [user, setUser] = React.useState({});\n  \n}",
                solution: "function UserProfile() {\n  const [user, setUser] = React.useState({ name: 'John' });\n  return <div>{user.name}</div>;\n}",
                testCases: [
                    { label: "Uses useState with object", test: "code.includes('useState({')" }
                ],
                language: "javascript"
            },
            {
                id: 69,
                title: "Event Handler",
                description: "Create a component with a button that calls handleClick when clicked.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Button() {\n  function handleClick() {\n    \n  }\n  \n}",
                solution: "function Button() {\n  function handleClick() {\n    console.log('Clicked');\n  }\n  return <button onClick={handleClick}>Click</button>;\n}",
                testCases: [
                    { label: "Has handleClick function", test: "code.includes('handleClick')" }
                ],
                language: "javascript"
            },
            {
                id: 70,
                title: "Display Number",
                description: "Create a component that displays a number prop in a span.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Display({ number }) {\n  \n}",
                solution: "function Display({ number }) {\n  return <span>{number}</span>;\n}",
                testCases: [
                    { label: "Uses number prop", test: "code.includes('number')" }
                ],
                language: "javascript"
            },
            {
                id: 71,
                title: "Child Components",
                description: "Create a parent component that renders a child component.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Parent() {\n  function Child() {\n    return <div>Child</div>;\n  }\n  \n}",
                solution: "function Parent() {\n  function Child() {\n    return <div>Child</div>;\n  }\n  return <Child />;\n}",
                testCases: [
                    { label: "Renders child component", test: "code.includes('<Child />')" }
                ],
                language: "javascript"
            },
            {
                id: 72,
                title: "Boolean Props",
                description: "Create a component that conditionally renders based on an 'active' boolean prop.",
                category: "react",
                difficulty: "medium",
                points: 15,
                starterCode: "function Status({ active }) {\n  \n}",
                solution: "function Status({ active }) {\n  return active ? <div>Active</div> : <div>Inactive</div>;\n}",
                testCases: [
                    { label: "Uses active prop", test: "code.includes('active')" }
                ],
                language: "javascript"
            },
            {
                id: 73,
                title: "Multiple Props",
                description: "Create a component that accepts 'firstName' and 'lastName' props.",
                category: "react",
                difficulty: "easy",
                points: 10,
                starterCode: "function Person({ firstName, lastName }) {\n  \n}",
                solution: "function Person({ firstName, lastName }) {\n  return <div>{firstName} {lastName}</div>;\n}",
                testCases: [
                    { label: "Uses firstName prop", test: "code.includes('firstName')" },
                    { label: "Uses lastName prop", test: "code.includes('lastName')" }
                ],
                language: "javascript"
            }
        ];

        // ==================== APP STATE ====================
        let currentUser = null;
        let currentChallenge = null;
        let currentFilter = 'all';

        // ==================== STAR BACKGROUND ====================
        function createStars() {
            const starsContainer = document.getElementById('starsBg');
            const starCount = 100;
            
            for (let i = 0; i < starCount; i++) {
                const star = document.createElement('div');
                star.className = 'star-bg';
                star.style.left = (Math.random() * 100) + '%';
                star.style.top = (Math.random() * 100) + '%';
                star.style.setProperty('--duration', (Math.random() * 3 + 2) + 's');
                star.style.animationDelay = (Math.random() * 5) + 's';
                const size = Math.random() * 3 + 1;
                star.style.width = size + 'px';
                star.style.height = size + 'px';
                starsContainer.appendChild(star);
            }
        }

        // ==================== INITIALIZATION ====================
        document.addEventListener('DOMContentLoaded', () => {
            DataStore.init();
            createStars();
            checkAuth();
        });

        function checkAuth() {
            currentUser = DataStore.getCurrentUser();
            if (currentUser) {
                updateNav();
                showPage('dashboard');
            } else {
                showPage('login');
            }
        }

        // ==================== NAVIGATION ====================
        function showPage(page) {
            // Hide all pages
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            
            // Show requested page
            const pageMap = {
                'login': 'loginPage',
                'register': 'registerPage',
                'dashboard': 'dashboardPage',
                'challenge': 'challengePage',
                'progress': 'progressPage',
                'leaderboard': 'leaderboardPage'
            };

            document.getElementById(pageMap[page]).classList.add('active');

            // Load page-specific data
            if (page === 'dashboard') loadDashboard();
            if (page === 'progress') loadProgress();
            if (page === 'leaderboard') loadLeaderboard();
        }

        function updateNav() {
            const navLinks = document.getElementById('navLinks');
            if (currentUser) {
                navLinks.innerHTML = `
                    <a class="nav-link" onclick="showPage('dashboard')">
                        <i class="fas fa-th"></i> Challenges
                    </a>
                    <a class="nav-link" onclick="showPage('progress')">
                        <i class="fas fa-chart-line"></i> Progress
                    </a>
                    <a class="nav-link" onclick="showPage('leaderboard')">
                        <i class="fas fa-trophy"></i> Leaderboard
                    </a>
                    <span class="points-badge">${currentUser.points} pts</span>
                    <span style="color: var(--gray);">|</span>
                    <span style="color: var(--gray);">${currentUser.username}</span>
                    <button class="btn btn-secondary" onclick="logout()">
                        <i class="fas fa-sign-out-alt"></i>
                    </button>
                `;
            } else {
                navLinks.innerHTML = `
                    <button class="btn btn-primary" onclick="showPage('login')">
                        <i class="fas fa-sign-in-alt"></i> Login
                    </button>
                `;
            }
        }

        // ==================== AUTH ====================
        document.getElementById('loginForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const email = document.getElementById('loginEmail').value;
            const password = document.getElementById('loginPassword').value;

            const users = DataStore.getUsers();
            const user = users.find(u => u.email === email && u.password === password);

            if (user) {
                currentUser = user;
                DataStore.setCurrentUser(user);
                updateNav();
                showPage('dashboard');
                showToast('Welcome back, ' + user.username + '!', 'success');
            } else {
                showToast('Invalid email or password', 'error');
            }
        });

        document.getElementById('registerForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const username = document.getElementById('registerUsername').value;
            const email = document.getElementById('registerEmail').value;
            const role = document.getElementById('registerRole').value;
            const password = document.getElementById('registerPassword').value;

            const users = DataStore.getUsers();
            
            if (users.find(u => u.email === email)) {
                showToast('Email already registered', 'error');
                return;
            }

            const newUser = {
                id: Date.now(),
                username,
                email,
                role,
                password,
                points: 0,
                createdAt: new Date().toISOString()
            };

            DataStore.saveUser(newUser);
            currentUser = newUser;
            DataStore.setCurrentUser(newUser);
            updateNav();
            showPage('dashboard');
            showToast('Account created successfully!', 'success');
        });

        function logout() {
            currentUser = null;
            DataStore.setCurrentUser(null);
            updateNav();
            showPage('login');
            showToast('Logged out successfully', 'success');
        }

        // ==================== DASHBOARD ====================
        function loadDashboard() {
            // Update stats
            const submissions = DataStore.getSubmissions().filter(s => s.userId === currentUser.id);
            const completedIds = [...new Set(submissions.filter(s => s.status === 'passed').map(s => s.challengeId))];
            
            document.getElementById('totalPoints').textContent = currentUser.points;
            document.getElementById('completedCount').textContent = completedIds.length;
            document.getElementById('submissionCount').textContent = submissions.length;

            // Calculate rank
            const leaderboard = DataStore.getLeaderboard();
            const rank = leaderboard.findIndex(u => u.id === currentUser.id) + 1;
            document.getElementById('userRank').textContent = rank > 0 ? '#' + rank : '-';

            renderChallenges();
        }

        function renderChallenges() {
            const grid = document.getElementById('challengesGrid');
            const submissions = DataStore.getSubmissions().filter(s => s.userId === currentUser.id);
            const completedIds = [...new Set(submissions.filter(s => s.status === 'passed').map(s => s.challengeId))];

            let filteredChallenges = challenges;
            if (currentFilter !== 'all') {
                filteredChallenges = challenges.filter(c => c.category === currentFilter);
            }

            grid.innerHTML = filteredChallenges.map(challenge => {
                const isCompleted = completedIds.includes(challenge.id);
                const difficultyClass = `difficulty-${challenge.difficulty}`;
                
                return `
                    <div class="challenge-card" onclick="openChallenge(${challenge.id})">
                        <div class="challenge-header">
                            <h3 class="challenge-title">${challenge.title}</h3>
                            <span class="challenge-category category-${challenge.category}">${challenge.category}</span>
                        </div>
                        <p class="challenge-description">${challenge.description}</p>
                        <div class="challenge-meta">
                            <div class="difficulty ${difficultyClass}">
                                <span class="difficulty-dot"></span>
                                <span>${challenge.difficulty}</span>
                            </div>
                            <div style="display: flex; gap: 0.5rem; align-items: center;">
                                ${isCompleted ? '<span class="completed-badge"><i class="fas fa-check"></i> Completed</span>' : ''}
                                <span class="challenge-points">${challenge.points} pts</span>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function filterChallenges(category) {
            currentFilter = category;
            
            // Update active button
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active');
                if (btn.dataset.category === category) {
                    btn.classList.add('active');
                }
            });

            renderChallenges();
        }

        // ==================== CHALLENGE ====================
        function openChallenge(id) {
            currentChallenge = challenges.find(c => c.id === id);
            if (!currentChallenge) return;

            document.getElementById('challengeTitle').textContent = currentChallenge.title;
            document.getElementById('challengeCategory').textContent = currentChallenge.category;
            document.getElementById('challengeCategory').className = `challenge-category category-${currentChallenge.category}`;
            document.getElementById('challengeDescription').textContent = currentChallenge.description;
            document.getElementById('challengePoints').textContent = currentChallenge.points + ' pts';
            
            const difficultyEl = document.getElementById('challengeDifficulty');
            difficultyEl.className = `difficulty difficulty-${currentChallenge.difficulty}`;
            difficultyEl.querySelector('span:last-child').textContent = currentChallenge.difficulty;

            document.getElementById('codeEditor').value = currentChallenge.starterCode;
            document.getElementById('currentLanguage').textContent = currentChallenge.language.toUpperCase();

            // Render test cases
            document.getElementById('testCases').innerHTML = currentChallenge.testCases.map((tc, i) => `
                <div class="test-case">
                    <div class="test-case-label">Test Case ${i + 1}: ${tc.label}</div>
                </div>
            `).join('');

            // Hide output panel
            document.getElementById('outputPanel').style.display = 'none';

            showPage('challenge');
        }

        function resetCode() {
            if (currentChallenge) {
                document.getElementById('codeEditor').value = currentChallenge.starterCode;
                document.getElementById('outputPanel').style.display = 'none';
            }
        }

        function submitCode() {
            if (!currentChallenge || !currentUser) return;

            const code = document.getElementById('codeEditor').value;
            const outputPanel = document.getElementById('outputPanel');
            const outputContent = document.getElementById('outputContent');
            const outputStatus = document.getElementById('outputStatus');

            outputPanel.style.display = 'block';
            outputStatus.textContent = 'Running...';
            outputStatus.style.color = 'var(--warning)';
            outputContent.textContent = '';
            outputContent.className = 'output-content';

            // Run test cases
            let passedTests = 0;
            const testResults = [];

            try {
                // Create a safe evaluation context
                const testFunctions = currentChallenge.testCases.map(tc => {
                    try {
                        // For HTML/CSS challenges, check string patterns
                        if (currentChallenge.language === 'html' || currentChallenge.language === 'css') {
                            const result = eval(tc.test);
                            testResults.push({ label: tc.label, passed: result });
                            if (result) passedTests++;
                            return result;
                        } else {
                            // For JS/React challenges, evaluate the code first
                            const func = new Function(code + '; return ' + tc.test.split('=')[0] + ';');
                            const result = func();
                            testResults.push({ label: tc.label, passed: result });
                            if (result) passedTests++;
                            return result;
                        }
                    } catch (e) {
                        testResults.push({ label: tc.label, passed: false, error: e.message });
                        return false;
                    }
                });

                const totalTests = currentChallenge.testCases.length;

                if (passedTests === totalTests) {
                    outputContent.textContent = `✓ All ${totalTests} tests passed!\n\nCongratulations! You earned ${currentChallenge.points} points.`;
                    outputContent.className = 'output-content output-success';
                    outputStatus.textContent = 'PASSED';
                    outputStatus.style.color = 'var(--success)';

                    // Update user points
                    currentUser.points += currentChallenge.points;
                    DataStore.updateUser(currentUser);

                    // Save submission
                    const submission = {
                        id: Date.now(),
                        userId: currentUser.id,
                        challengeId: currentChallenge.id,
                        code: code,
                        status: 'passed',
                        pointsEarned: currentChallenge.points,
                        date: new Date().toISOString()
                    };
                    DataStore.saveSubmission(submission);

                    showToast('Great job! Challenge completed! +' + currentChallenge.points + ' points', 'success');
                } else {
                    outputContent.textContent = `✗ ${passedTests}/${totalTests} tests passed\n\nFailed tests:\n` + 
                        testResults.filter(r => !r.passed).map(r => '  - ' + r.label + (r.error ? ': ' + r.error : '')).join('\n');
                    outputContent.className = 'output-content output-error';
                    outputStatus.textContent = 'FAILED';
                    outputStatus.style.color = 'var(--danger)';

                    // Save failed submission
                    const submission = {
                        id: Date.now(),
                        userId: currentUser.id,
                        challengeId: currentChallenge.id,
                        code: code,
                        status: 'failed',
                        pointsEarned: 0,
                        date: new Date().toISOString()
                    };
                    DataStore.saveSubmission(submission);

                    showToast('Some tests failed. Keep trying!', 'warning');
                }
            } catch (e) {
                outputContent.textContent = 'Error: ' + e.message;
                outputContent.className = 'output-content output-error';
                outputStatus.textContent = 'ERROR';
                outputStatus.style.color = 'var(--danger)';
            }
        }

        // ==================== PROGRESS ====================
        function loadProgress() {
            const submissions = DataStore.getSubmissions().filter(s => s.userId === currentUser.id);

            // Calculate category progress
            const categories = ['html', 'css', 'javascript', 'react'];
            const categoryCounts = { html: 0, css: 0, javascript: 0, react: 0 };
            const categoryTotal = { html: 10, css: 10, javascript: 20, react: 20 };

            const passedSubmissions = submissions.filter(s => s.status === 'passed');
            const completedChallenges = [...new Set(passedSubmissions.map(s => s.challengeId))];

            completedChallenges.forEach(id => {
                const challenge = challenges.find(c => c.id === id);
                if (challenge) {
                    categoryCounts[challenge.category]++;
                }
            });

            categories.forEach(cat => {
                document.getElementById(cat + 'Progress').textContent = 
                    `${categoryCounts[cat]}/${categoryTotal[cat]} completed`;
                document.getElementById(cat + 'Fill').style.width = 
                    `${(categoryCounts[cat] / categoryTotal[cat]) * 100}%`;
            });

            // Render recent submissions
            const submissionsList = document.getElementById('submissionsList');
            const recentSubmissions = submissions.sort((a, b) => new Date(b.date) - new Date(a.date)).slice(0, 10);

            if (recentSubmissions.length === 0) {
                submissionsList.innerHTML = `
                    <div style="padding: 2rem; text-align: center; color: var(--gray);">
                        No submissions yet. Start solving challenges!
                    </div>
                `;
            } else {
                submissionsList.innerHTML = recentSubmissions.map(sub => {
                    const challenge = challenges.find(c => c.id === sub.challengeId);
                    return `
                        <div class="submission-item">
                            <div>
                                <div class="submission-challenge">${challenge ? challenge.title : 'Unknown'}</div>
                                <div class="submission-date">${new Date(sub.date).toLocaleDateString()}</div>
                            </div>
                            <span class="submission-status status-${sub.status}">
                                ${sub.status === 'passed' ? '✓ Passed' : '✗ Failed'}
                            </span>
                        </div>
                    `;
                }).join('');
            }
        }

        // ==================== LEADERBOARD ====================
        function loadLeaderboard() {
            const leaderboard = DataStore.getLeaderboard();
            const tbody = document.getElementById('leaderboardBody');

            if (leaderboard.length === 0) {
                tbody.innerHTML = `
                    <tr>
                        <td colspan="4" style="text-align: center; padding: 2rem; color: var(--gray);">
                            No users yet. Be the first to join!
                        </td>
                    </tr>
                `;
                return;
            }

            tbody.innerHTML = leaderboard.map((user, index) => {
                let rankClass = '';
                let rankDisplay = index + 1;
                
                if (index === 0) { rankClass = 'rank-gold'; rankDisplay = '🥇'; }
                else if (index === 1) { rankClass = 'rank-silver'; rankDisplay = '🥈'; }
                else if (index === 2) { rankClass = 'rank-bronze'; rankDisplay = '🥉'; }

                return `
                    <tr>
                        <td><span class="leaderboard-rank ${rankClass}">${rankDisplay}</span></td>
                        <td>
                            <div class="leaderboard-user">
                                <div class="leaderboard-avatar">${user.username.charAt(0).toUpperCase()}</div>
                                <span>${user.username}</span>
                            </div>
                        </td>
                        <td><span style="color: ${user.role === 'instructor' ? 'var(--warning)' : 'var(--gray)'}">${user.role}</span></td>
                        <td><span class="leaderboard-points">${user.points} pts</span></td>
                    </tr>
                `;
            }).join('');
        }

        // ==================== UTILITIES ====================
        function showToast(message, type = 'info') {
            const container = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            toast.className = `toast ${type}`;
            
            let icon = 'ℹ';
            if (type === 'success') icon = '✓';
            if (type === 'error') icon = '✗';
            if (type === 'warning') icon = '⚠';
            
            toast.innerHTML = `<span>${icon}</span> ${message}`;
            container.appendChild(toast);

            setTimeout(() => {
                toast.style.animation = 'slideIn 0.3s ease reverse';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function switchTab(tab) {
            document.querySelectorAll('.editor-tab').forEach(t => t.classList.remove('active'));
            if (tab === 'code') document.getElementById('codeTab').classList.add('active');
        }
    </script>

<footer style="
    position: relative; 
    width: 100%; 
    padding: 60px 20px; 
    background: linear-gradient(-45deg, #0f172a, #1e293b, #111827, #0f172a); 
    background-size: 400% 400%; 
    animation: gradientBG 15s ease infinite; 
    border-top: 2px solid rgba(99, 102, 241, 0.4); 
    margin-top: 50px; 
    overflow: hidden; 
    font-family: 'Poppins', sans-serif;">

    <div style="
        position: absolute; 
        top: 0; left: 50%; 
        transform: translateX(-50%); 
        width: 300px; height: 3px; 
        background: linear-gradient(90deg, transparent, #6366f1, #ec4899, transparent); 
        box-shadow: 0 0 20px #6366f1;">
    </div>

    <div style="
        max-width: 1200px; 
        margin: 0 auto; 
        display: flex; 
        flex-direction: column; 
        align-items: center; 
        gap: 30px; 
        position: relative; 
        z-index: 2;">

        <div style="display: flex; gap: 30px;">
            <a href="https://github.com/TuradCSP" target="_blank" style="color: #6366f1; font-size: 2rem; transition: 0.5s; filter: drop-shadow(0 0 8px #6366f1);"><i class="fab fa-github"></i></a>
            <a href="https://www.linkedin.com/in/md-turad-ahamed-221028255/" target="_blank" style="color: #0077b5; font-size: 2rem; transition: 0.5s; filter: drop-shadow(0 0 8px #0077b5);"><i class="fab fa-linkedin"></i></a>
            <a href="https://www.facebook.com/turad.ahmed.1/" target="_blank" style="color: #1877f2; font-size: 2rem; transition: 0.5s; filter: drop-shadow(0 0 8px #1877f2);"><i class="fab fa-facebook"></i></a>
        </div>

        <p style="
            color: rgba(255, 255, 255, 0.7); 
            font-size: 1.1rem; 
            letter-spacing: 1px; 
            text-align: center; 
            margin: 0;">
            © 2026 <span style="color: #fff; text-shadow: 0 0 10px rgba(255,255,255,0.5);">Code Hub</span> | 
            Designed & Developed by 
            <strong style="
                background: linear-gradient(90deg, #6366f1, #ec4899, #00d2ff, #6366f1);
                background-size: 300% auto;
                -webkit-background-clip: text;
                -webkit-text-fill-color: transparent;
                font-weight: 900;
                font-size: 1.3rem;
                text-transform: uppercase;
                animation: textFlow 4s linear infinite;
                display: inline-block;">
                TURADCSP
            </strong>
        </p>
    </div>

    <style>
        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        @keyframes textFlow {
            0% { background-position: 0% center; }
            100% { background-position: 300% center; }
        }
        footer a:hover {
            transform: translateY(-10px) scale(1.2);
            filter: brightness(1.5) drop-shadow(0 0 15px currentColor) !important;
        }
    </style>
</footer>
</footer>
   
</body>
</html>
