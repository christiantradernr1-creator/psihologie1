<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Psihologia în Acțiune</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: #333;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 2rem;
        }
        
        .container {
            max-width: 1200px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
            overflow: hidden;
            margin: 2rem 0;
        }
        
        header {
            background: #4e54c8;
            color: white;
            padding: 1.5rem;
            text-align: center;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        
        .slides-container {
            position: relative;
            height: 600px;
            overflow: hidden;
        }
        
        .slide {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            padding: 2rem;
            opacity: 0;
            transition: opacity 0.8s ease;
            display: flex;
            flex-direction: column;
            overflow-y: auto;
        }
        
        .slide.active {
            opacity: 1;
            z-index: 10;
        }
        
        .slide-number {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: #4e54c8;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }
        
        .slide-title {
            color: #4e54c8;
            font-size: 2rem;
            margin-bottom: 1.5rem;
            text-align: center;
            border-bottom: 2px solid #4e54c8;
            padding-bottom: 0.5rem;
        }
        
        .slide-content {
            display: flex;
            flex: 1;
            gap: 1.5rem;
            align-items: center;
        }
        
        .slide-text {
            flex: 1;
            font-size: 1.2rem;
            line-height: 1.6;
        }
        
        .slide-image {
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .slide-image img {
            max-width: 100%;
            max-height: 300px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .graph-container {
            width: 100%;
            height: 250px;
            background: #f8f9fa;
            border-radius: 10px;
            padding: 1rem;
            display: flex;
            align-items: flex-end;
            gap: 2rem;
            justify-content: center;
        }
        
        .graph-bar {
            width: 80px;
            background: linear-gradient(to top, #4e54c8, #8f94fb);
            border-radius: 5px 5px 0 0;
            position: relative;
            transition: height 1.5s ease;
        }
        
        .graph-label {
            position: absolute;
            bottom: -30px;
            left: 0;
            right: 0;
            text-align: center;
            font-weight: bold;
        }
        
        .graph-value {
            position: absolute;
            top: -25px;
            left: 0;
            right: 0;
            text-align: center;
            font-weight: bold;
        }
        
        .controls {
            display: flex;
            justify-content: space-between;
            padding: 1rem 2rem;
            background: #f8f9fa;
        }
        
        button {
            background: #4e54c8;
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 30px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: bold;
            transition: background 0.3s ease;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        button:hover {
            background: #3a3ea9;
        }
        
        button:disabled {
            background: #cccccc;
            cursor: not-allowed;
        }
        
        .icons {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 1.5rem 0;
        }
        
        .icon {
            text-align: center;
            font-size: 2.5rem;
            color: #4e54c8;
        }
        
        .icon i {
            margin-bottom: 0.5rem;
        }
        
        .icon span {
            display: block;
            font-size: 0.9rem;
            font-weight: bold;
        }
        
        .quote {
            font-style: italic;
            text-align: center;
            font-size: 1.5rem;
            padding: 2rem;
            background: #f8f9fa;
            border-radius: 10px;
            margin: 1rem 0;
        }
        
        .author {
            text-align: right;
            margin-top: 1rem;
            font-weight: bold;
        }
        
        .reflection {
            background: #f0f4ff;
            padding: 1.5rem;
            border-radius: 10px;
            border-left: 5px solid #4e54c8;
        }
        
        .stroop-test {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            align-items: center;
            margin: 1rem 0;
        }
        
        .stroop-word {
            font-size: 2rem;
            font-weight: bold;
            padding: 0.5rem 1rem;
            border-radius: 5px;
        }
        
        .application-list {
            list-style-type: none;
            margin: 1rem 0;
        }
        
        .application-list li {
            margin-bottom: 1rem;
            padding-left: 2rem;
            position: relative;
        }
        
        .application-list li:before {
            content: "•";
            color: #4e54c8;
            font-weight: bold;
            position: absolute;
            left: 0;
            font-size: 1.5rem;
        }
        
        .title-page {
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100%;
            padding: 2rem;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }
        
        .title-page h1 {
            font-size: 3rem;
            color: #4e54c8;
            margin-bottom: 2rem;
        }
        
        .title-page .theme {
            font-size: 1.8rem;
            color: #2c3e50;
            margin-bottom: 3rem;
            max-width: 800px;
            line-height: 1.4;
        }
        
        .title-page .details {
            margin-top: 3rem;
            font-size: 1.2rem;
            color: #2c3e50;
        }
        
        .title-page .coordinator, .title-page .author {
            margin: 0.5rem 0;
            font-weight: bold;
        }
        
        .title-page .group {
            margin-top: 1rem;
            font-style: italic;
        }
        
        .title-page .faculty {
            margin-top: 3rem;
            font-weight: bold;
            color: #4e54c8;
        }
        
        .interactive-question {
            background: #e3f2fd;
            padding: 1.5rem;
            border-radius: 10px;
            margin: 1rem 0;
            text-align: center;
            border-left: 5px solid #2196f3;
        }
        
        .poll-options {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 1rem;
            flex-wrap: wrap;
        }
        
        .poll-option {
            background: #4e54c8;
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 30px;
            cursor: pointer;
            transition: background 0.3s ease;
        }
        
        .poll-option:hover {
            background: #3a3ea9;
        }
        
        .quiz-container {
            background: #f5f5f5;
            padding: 1.5rem;
            border-radius: 10px;
            margin: 1rem 0;
        }
        
        .quiz-question {
            font-weight: bold;
            margin-bottom: 1rem;
        }
        
        .quiz-options {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }
        
        .quiz-option {
            padding: 0.8rem;
            background: white;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s ease;
        }
        
        .quiz-option:hover {
            background: #e3f2fd;
        }
        
        .video-container {
            display: flex;
            justify-content: center;
            margin: 1rem 0;
        }
        
        .video-placeholder {
            width: 100%;
            max-width: 560px;
            height: 315px;
            background: #f0f0f0;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            color: #666;
        }
        
        @media (max-width: 900px) {
            .slide-content {
                flex-direction: column;
            }
            
            .slide-image {
                order: -1;
            }
            
            .slide-title {
                font-size: 1.5rem;
            }
            
            .slide-text {
                font-size: 1rem;
            }
            
            .graph-container {
                height: 200px;
            }
            
            .graph-bar {
                width: 50px;
            }
            
            .title-page h1 {
                font-size: 2rem;
            }
            
            .title-page .theme {
                font-size: 1.4rem;
            }
            
            .poll-options {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Psihologia în Acțiune</h1>
        <p>O călătorie interactivă prin metodele psihologiei aplicate</p>
    </header>
    
    <div class="container">
        <div class="slides-container">
            <!-- Slide 0 - Pagina de titlu -->
            <div class="slide active">
                <div class="title-page">
                    <h1>PSIHOLOGIA ÎN ACȚIUNE</h1>
                    <div class="theme">Importanța metodelor psihologiei în comunicarea medicală și nu numai</div>
                    
                    <div class="details">
                        <div class="coordinator">Coordonator: Scoropad Rodica</div>
                        <div class="author">Realizat de: Butnaru Cristian</div>
                        <div class="group">AM-35</div>
                    </div>
                    
                    <div class="faculty">Colegiul de Medicină Ungheni</div>
                </div>
            </div>
            
            <!-- Slide 1 - Introducere interactivă -->
            <div class="slide">
                <div class="slide-number">1</div>
                <h2 class="slide-title">Introducere Interactivă</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Bun venit! Această prezentare explorează metodele psihologiei și aplicațiile lor practice în mediul medical.</p>
                        
                        <div class="interactive-question">
                            <p><strong>Care este experiența ta anterioară cu psihologia?</strong></p>
                            <div class="poll-options">
                                <div class="poll-option" onclick="alert('Mulțumim! Vom adapta prezentarea pentru începători.')">Nicio experiență</div>
                                <div class="poll-option" onclick="alert('Excelent! Poți contribui cu perspective valoroase.')">Câteva cunoștințe</div>
                                <div class="poll-option" onclick="alert('Perfect! Sperăm să găsești informații noi.')">Studii în domeniu</div>
                            </div>
                        </div>
                        
                        <p>Vom explora cum aceste metode ne ajută să înțelegem comportamentul uman și să îmbunătățim interacțiunile sociale în mediul medical.</p>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1576091160399-112ba8d25d15?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Comunicare medicală">
                    </div>
                </div>
            </div>
            
            <!-- Slide 2 - Obiective -->
            <div class="slide">
                <div class="slide-number">2</div>
                <h2 class="slide-title">Obiectivele Prezentării</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Prin această prezentare, ne propunem să:</p>
                        <ul class="application-list">
                            <li>Prezentăm principalele metode de cercetare în psihologie</li>
                            <li>Demonstrăm aplicabilitatea practică a acestor metode</li>
                            <li>Explorăm conexiunea dintre psihologie și medicina</li>
                            <li>Oferim exemple concrete și interactive</li>
                            <li>Încurajăm reflecția personală asupra subiectului</li>
                        </ul>
                        
                        <div class="interactive-question">
                            <p><strong>Care obiectiv ți se pare cel mai relevant?</strong></p>
                            <div class="poll-options">
                                <div class="poll-option" onclick="alert('Vom explora mai multe exemple practice!')">Exemple practice</div>
                                <div class="poll-option" onclick="alert('Vom analiza această conexiune!')">Conexiunea cu medicina</div>
                            </div>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1559757148-5c350d0d3c56?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Obiective">
                    </div>
                </div>
            </div>
            
            <!-- Slide 3 - Metode principale -->
            <div class="slide">
                <div class="slide-number">3</div>
                <h2 class="slide-title">Metodele Principale în Psihologie</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Psihologia utilizează diverse metode științifice pentru a studia comportamentul și procesele mentale:</p>
                        
                        <div class="icons">
                            <div class="icon">
                                <i class="fas fa-eye"></i>
                                <span>Observarea</span>
                            </div>
                            <div class="icon">
                                <i class="fas fa-comments"></i>
                                <span>Convorbirea</span>
                            </div>
                            <div class="icon">
                                <i class="fas fa-flask"></i>
                                <span>Experimentul</span>
                            </div>
                            <div class="icon">
                                <i class="fas fa-tasks"></i>
                                <span>Testarea</span>
                            </div>
                        </div>
                        
                        <div class="quiz-container">
                            <div class="quiz-question">Care metodă crezi că este cea mai importantă în medicina?</div>
                            <div class="quiz-options">
                                <div class="quiz-option" onclick="alert('Corect! Observarea este esențială!')">Observarea</div>
                                <div class="quiz-option" onclick="alert('Bună alegere! Comunicarea este cheia!')">Convorbirea</div>
                                <div class="quiz-option" onclick="alert('Interesant! Experimentele testează tratamente!')">Experimentul</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Slide 4 - Observarea -->
            <div class="slide">
                <div class="slide-number">4</div>
                <h2 class="slide-title">Observarea Sistematică</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Observarea sistematică este fundamentală în psihologie și medicină.</p>
                        <p>Studiu efectuat pe studenții Colegiului de Medicină Ungheni:</p>
                        
                        <div class="graph-container">
                            <div class="graph-bar" style="height: 70%;">
                                <div class="graph-value">70%</div>
                                <div class="graph-label">Pe telefon</div>
                            </div>
                            <div class="graph-bar" style="height: 30%;">
                                <div class="graph-value">30%</div>
                                <div class="graph-label">Discuții</div>
                            </div>
                        </div>
                        
                        <p class="reflection">Am observat că majoritatea studenților preferă telefonul în pauze, reducând interacțiunile sociale directe.</p>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1581338834647-b0fb40704e21?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Observare">
                    </div>
                </div>
            </div>
            
            <!-- Slide 5 - Convorbirea -->
            <div class="slide">
                <div class="slide-number">5</div>
                <h2 class="slide-title">Convorbirea ca Metodă</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Convorbirea permite accesul la gânduri, sentimente și experiențe personale.</p>
                        <div class="reflection">
                            <p><strong>Exemplu dialog medical:</strong></p>
                            <p>"Ce simți când intri la un pacient grav?"</p>
                            <p>"Mă simt responsabil și încerc să transmit calm."</p>
                        </div>
                        
                        <div class="interactive-question">
                            <p><strong>Care este cel mai important aspect al conversației cu un pacient?</strong></p>
                            <div class="poll-options">
                                <div class="poll-option" onclick="alert('Excelent! Empatia este cheia!')">Empatia</div>
                                <div class="poll-option" onclick="alert('Important! Claritatea evită confuziile!')">Claritatea</div>
                            </div>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1542744173-8e7e53415bb0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Conversație">
                    </div>
                </div>
            </div>
            
            <!-- Slide 6 - Experimentul -->
            <div class="slide">
                <div class="slide-number">6</div>
                <h2 class="slide-title">Experimentul Psihologic</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Experimentele studiază relații de cauzalitate între variabile.</p>
                        <p>Exemplu clasic: efectul placebo - pacienții care cred că primesc tratament manifestă îmbunătățiri.</p>
                        
                        <div class="quiz-container">
                            <div class="quiz-question">Care este factorul cel mai important în efectul placebo?</div>
                            <div class="quiz-options">
                                <div class="quiz-option" onclick="alert('Corect! Așteptările sunt cruciale!')">Așteptările pacientului</div>
                                <div class="quiz-option" onclick="alert('Parțial corect!')">Credința în medicament</div>
                            </div>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1576086213369-97a306d36557?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Experiment">
                    </div>
                </div>
            </div>
            
            <!-- Slide 7 - Testul Stroop -->
            <div class="slide">
                <div class="slide-number">7</div>
                <h2 class="slide-title">Testul Psihologic - Stroop</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Testele măsoară abilități cognitive și stări emoționale.</p>
                        <p>Testul Stroop demonstrează interferența în procesarea informațiilor.</p>
                        
                        <div class="stroop-test">
                            <div class="stroop-word" style="color: red;">ALBASTRU</div>
                            <div class="stroop-word" style="color: green;">ROȘU</div>
                            <div class="stroop-word" style="color: blue;">VERDE</div>
                        </div>
                        
                        <p>Încercați să denumiți culoarea, nu să citiți textul!</p>
                    </div>
                </div>
            </div>
            
            <!-- Slide 8 - Metoda biografică -->
            <div class="slide">
                <div class="slide-number">8</div>
                <h2 class="slide-title">Metoda Biografică</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Studierea istoriei de viață pentru a înțelege dezvoltarea personalității.</p>
                        <ul class="application-list">
                            <li>Analiza jurnalelor personale</li>
                            <li>Interviuri autobiografice</li>
                            <li>Studierea documentelor personale</li>
                        </ul>
                        <p class="reflection">Biografiile pacienților arată cum experiențele modelăază atitudinile față de sănătate.</p>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1484480974693-6ca0a78fb36b?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Biografie">
                    </div>
                </div>
            </div>
            
            <!-- Slide 9 - Modelarea -->
            <div class="slide">
                <div class="slide-number">9</div>
                <h2 class="slide-title">Modelarea și Stimularea</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Învățarea prin observare și expunere controlată la situații.</p>
                        <div class="reflection">
                            <p><strong>Simulare medic-pacient:</strong></p>
                            <p>Studenții exersează comunicarea cu pacienți simulati.</p>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1551601651-2a8555f1a136?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Simulare">
                    </div>
                </div>
            </div>
            
            <!-- Slide 10 - Aplicații medicale -->
            <div class="slide">
                <div class="slide-number">10</div>
                <h2 class="slide-title">Aplicații în Medicina</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Psihologia în comunicarea medicală:</p>
                        <ul class="application-list">
                            <li>Comunicarea empatică a diagnosticului</li>
                            <li>Motivarea pacienților pentru tratament</li>
                            <li>Managementul emoțiilor în criză</li>
                            <li>Reducerea anxietății pre-intervenție</li>
                        </ul>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1586773860418-d37222d8fce3?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Aplicații medicale">
                    </div>
                </div>
            </div>
            
            <!-- Slide 11 - Studiu de caz -->
            <div class="slide">
                <div class="slide-number">11</div>
                <h2 class="slide-title">Studiu de Caz Practic</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p><strong>Caz:</strong> Pacient refuză tratament post-infarct.</p>
                        <div class="reflection">
                            <p><strong>Abordare psihologică:</strong></p>
                            <ul>
                                <li>Observarea comportamentului</li>
                                <li>Convorbire pentru înțelegerea temerilor</li>
                                <li>Testarea nivelului de anxietate</li>
                                <li>Metode de motivare</li>
                            </ul>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1559757148-5c350d0d3c56?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Studiu de caz">
                    </div>
                </div>
            </div>
            
            <!-- Slide 12 - Importanța metodelor -->
            <div class="slide">
                <div class="slide-number">12</div>
                <h2 class="slide-title">Importanța Metodelor Psihologice</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Metodele psihologice sunt esențiale pentru:</p>
                        <ul class="application-list">
                            <li>Înțelegerea științifică a comportamentului</li>
                            <li>Intervenții eficiente în psihoterapie</li>
                            <li>Îmbunătățirea relațiilor profesionale</li>
                            <li>Diagnosticul tulburărilor psihologice</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <!-- Slide 13 - Reflecție personală -->
            <div class="slide">
                <div class="slide-number">13</div>
                <h2 class="slide-title">Reflecție Personală</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <div class="reflection">
                            <p>Acest proiect mi-a oferit o perspectivă profundă asupra psihologiei aplicate în medicină.</p>
                            <p>Am înțeles că metodele psihologice sunt unelte practice pentru îmbunătățirea relațiilor medic-pacient.</p>
                            <p>Ca viitor profesionist medical, recunosc valoarea cunoașterii psihologice.</p>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1494178270175-e96de2971df9?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Reflecție">
                    </div>
                </div>
            </div>
            
            <!-- Slide 14 - Concluzii -->
            <div class="slide">
                <div class="slide-number">14</div>
                <h2 class="slide-title">Concluzii</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Metodele psihologice oferă instrumente valoroase pentru înțelegerea comportamentului uman.</p>
                        <p>Utilizarea combinată a acestor metode oferă o imagine completă a fenomenelor psihologice.</p>
                        <div class="quote">
                            "Cunoașterea este rezultatul interacțiunii dintre ceea ce observăm și modul în care gândim."
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Concluzii">
                    </div>
                </div>
            </div>
            
            <!-- Slide 15 - Întrebări finale -->
            <div class="slide">
                <div class="slide-number">15</div>
                <h2 class="slide-title">Întrebări și Discuții</h2>
                <div class="slide-content">
                    <div class="slide-text">
                        <p>Vă mulțumim pentru atenție!</p>
                        
                        <div class="interactive-question">
                            <p><strong>Ce întrebări aveți?</strong></p>
                            <ul>
                                <li>Cum ați aplica aceste metode în practica medicală?</li>
                                <li>Care metodă v-a interesat cel mai mult?</li>
                            </ul>
                        </div>
                        
                        <div class="reflection">
                            <p><strong>Butnaru Cristian, Colegiul de Medicină Ungheni</strong></p>
                            <p><strong>Coordonator: Scoropad Rodica</strong></p>
                        </div>
                    </div>
                    <div class="slide-image">
                        <img src="https://images.unsplash.com/photo-1543269865-cbf427effbad?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Întrebări">
                    </div>
                </div>
            </div>
        </div>
        
        <div class="controls">
            <button id="prev-btn"><i class="fas fa-arrow-left"></i> Anterior</button>
            <button id="next-btn">Următorul <i class="fas fa-arrow-right"></i></button>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const slides = document.querySelectorAll('.slide');
            const prevBtn = document.getElementById('prev-btn');
            const nextBtn = document.getElementById('next-btn');
            let currentSlide = 0;
            
            function showSlide(index) {
                slides.forEach(slide => {
                    slide.classList.remove('active');
                });
                
                slides[index].classList.add('active');
                currentSlide = index;
                
                prevBtn.disabled = index === 0;
                nextBtn.disabled = index === slides.length - 1;
            }
            
            prevBtn.addEventListener('click', () => {
                if (currentSlide > 0) {
                    showSlide(currentSlide - 1);
                }
            });
            
            nextBtn.addEventListener('click', () => {
                if (currentSlide < slides.length - 1) {
                    showSlide(currentSlide + 1);
                }
            });
            
            document.addEventListener('keydown', (e) => {
                if (e.key === 'ArrowLeft' && currentSlide > 0) {
                    showSlide(currentSlide - 1);
                } else if (e.key === 'ArrowRight' && currentSlide < slides.length - 1) {
                    showSlide(currentSlide + 1);
                }
            });
            
            showSlide(0);
            
            setTimeout(() => {
                document.querySelectorAll('.graph-bar').forEach(bar => {
                    bar.style.height = bar.style.height;
                });
            }, 500);
        });
    </script>
</body>
</html>
