<!DOCTYPE html>  
<html lang="es">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Saglez - Ropa Usada con Estilo</title>  
    <link href="https://fonts.googleapis.com/css2?family=Nosifer&family=Orbitron:wght@400;700;900&family=Patrick+Hand+SC&family=Reenie+Beanie&display=swap" rel="stylesheet">  
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  
  
        body {  
            font-family: 'Patrick Hand SC', cursive;  
            background: linear-gradient(45deg, #FDF8F3 0%, #F29EB3 25%, #D93D3D 50%, #A8C686 75%, #FDF8F3 100%);  
            background-size: 400% 400%;  
            animation: grungeBg 20s ease infinite;  
            color: #333;  
            overflow-x: hidden;  
            position: relative;  
        }  
  
        @keyframes grungeBg {  
            0% { background-position: 0% 50%; }  
            50% { background-position: 100% 50%; }  
            100% { background-position: 0% 50%; }  
        }  
  
        /* Texturas y ruido */  
        body::before {  
            content: '';  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background-image:   
                radial-gradient(circle at 20% 80%, rgba(255,255,255,0.3) 0%, transparent 50%),  
                radial-gradient(circle at 80% 20%, rgba(255,255,255,0.2) 0%, transparent 50%),  
                radial-gradient(circle at 40% 40%, rgba(248,248,243,0.1) 0%, transparent 50%);  
            pointer-events: none;  
            z-index: 1000;  
        }  
  
        /* Header */  
        header {  
            position: sticky;  
            top: 0;  
            background: rgba(253, 248, 243, 0.95);  
            backdrop-filter: blur(10px);  
            border-bottom: 3px solid #D93D3D;  
            box-shadow: 0 8px 32px rgba(217, 61, 61, 0.3);  
            z-index: 100;  
            padding: 1rem 0;  
        }  
  
        nav {  
            max-width: 1200px;  
            margin: 0 auto;  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            padding: 0 2rem;  
        }  
  
        .logo {  
            font-family: 'Nosifer', cursive;  
            font-size: 2.5rem;  
            background: linear-gradient(45deg, #F29EB3, #D93D3D, #A8C686);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            background-clip: text;  
            text-shadow: 3px 3px 0 #FDF8F3, 6px 6px 0 #D93D3D;  
            transform: rotate(-2deg);  
        }  
  
        .nav-links {  
            display: flex;  
            list-style: none;  
            gap: 2rem;  
        }  
  
        .nav-links a {  
            color: #D93D3D;  
            text-decoration: none;  
            font-weight: bold;  
            font-size: 1.1rem;  
            position: relative;  
            transition: all 0.3s ease;  
            padding: 0.5rem 1rem;  
            border-radius: 25px;  
            background: rgba(253, 248, 243, 0.7);  
        }  
  
        .nav-links a:hover {  
            background: #F29EB3;  
            color: white;  
            transform: translateY(-3px);  
            box-shadow: 0 5px 15px rgba(242, 158, 179, 0.4);  
        }  
  
        /* Hero Section */  
        .hero {  
            min-height: 100vh;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            position: relative;  
            padding: 2rem;  
            text-align: center;  
        }  
  
        .hero-content {  
            max-width: 800px;  
            z-index: 2;  
            position: relative;  
        }  
  
        .hero h1 {  
            font-family: 'Orbitron', monospace;  
            font-size: clamp(3rem, 8vw, 6rem);  
            font-weight: 900;  
            background: linear-gradient(45deg, #F29EB3, #D93D3D, #A8C686, #FDF8F3);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            background-clip: text;  
            margin-bottom: 1rem;  
            animation: wavy 3s ease-in-out infinite;  
            text-shadow: 4px 4px 0 rgba(0,0,0,0.1);  
        }  
  
        @keyframes wavy {  
            0%, 100% { transform: skew(0deg, 0deg); }  
            25% { transform: skew(2deg, -1deg); }  
            75% { transform: skew(-2deg, 1deg); }  
        }  
  
        .hero p {  
            font-family: 'Reenie Beanie', cursive;  
            font-size: clamp(1.5rem, 4vw, 2.5rem);  
            color: #D93D3D;  
            margin-bottom: 2rem;  
            line-height: 1.4;  
        }  
  
        .cta-button {  
            display: inline-block;  
            background: linear-gradient(45deg, #D93D3D, #F29EB3);  
            color: white;  
            padding: 1.2rem 3rem;  
            font-size: 1.3rem;  
            font-weight: bold;  
            text-decoration: none;  
            border-radius: 50px;  
            box  
