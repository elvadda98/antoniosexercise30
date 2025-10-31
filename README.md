<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Everyday & Specialized Terms</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #43e97b, #38f9d7);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.3em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.1em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #43e97b, #38f9d7);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(67, 233, 123, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f0fff4, #e8fcf7);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #43e97b;
            box-shadow: 0 4px 15px rgba(67, 233, 123, 0.2);
        }

        .word-bank h3 {
            color: #43e97b;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #43e97b, #38f9d7);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(67, 233, 123, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(67, 233, 123, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #43e97b;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #43e97b;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #43e97b;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(67, 233, 123, 0.2);
        }

        .option.selected {
            background: #43e97b;
            color: white;
            border-color: #43e97b;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #43e97b;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #43e97b;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(67, 233, 123, 0.2);
        }

        .match-item.selected {
            background: #e8fcf7;
            border-color: #43e97b;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #43e97b, #38f9d7);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(67, 233, 123, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(67, 233, 123, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #43e97b, #38f9d7);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(67, 233, 123, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #43e97b;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #43e97b;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #43e97b;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Everyday & Specialized Terms</h1>
            <p>Test your knowledge of these English terms!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #43e97b;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>nobody</h3>
                    <p><strong>Definition:</strong> No person; not anyone.</p>
                    <p><strong>Usage:</strong> Used as a pronoun to indicate the absence of people.</p>
                    <p class="example"><strong>Example:</strong> "There was nobody at home when I arrived."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>weed</h3>
                    <p><strong>Definition:</strong> Slang term for marijuana or cannabis.</p>
                    <p><strong>Usage:</strong> Informal term for the psychoactive drug derived from the cannabis plant.</p>
                    <p class="example"><strong>Example:</strong> "Some states have legalized the recreational use of weed."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>empty</h3>
                    <p><strong>Definition:</strong> Containing nothing; not filled or occupied.</p>
                    <p><strong>Usage:</strong> Can describe physical spaces, containers, or metaphorical concepts.</p>
                    <p class="example"><strong>Example:</strong> "The bottle was completely empty after he drank all the water."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>usually</h3>
                    <p><strong>Definition:</strong> Under normal conditions; generally.</p>
                    <p><strong>Usage:</strong> Adverb indicating what typically or normally happens.</p>
                    <p class="example"><strong>Example:</strong> "I usually have coffee with breakfast every morning."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>fault</h3>
                    <p><strong>Definition:</strong> Responsibility for a mistake or offense; blame.</p>
                    <p><strong>Usage:</strong> Can refer to personal responsibility or geological fractures.</p>
                    <p class="example"><strong>Example:</strong> "It wasn't my fault that we missed the train."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>pain</h3>
                    <p><strong>Definition:</strong> Physical suffering or discomfort caused by illness or injury.</p>
                    <p><strong>Usage:</strong> Can also refer to emotional distress or annoyance.</p>
                    <p class="example"><strong>Example:</strong> "She felt a sharp pain in her back after lifting the heavy box."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>season ticket</h3>
                    <p><strong>Definition:</strong> A ticket that gives the holder access to multiple events over a period of time.</p>
                    <p><strong>Usage:</strong> Common for sports events, theater performances, or public transportation.</p>
                    <p class="example"><strong>Example:</strong> "He bought a season ticket for all the home games of his favorite football team."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>deaf</h3>
                    <p><strong>Definition:</strong> Unable to hear; partially or completely lacking the sense of hearing.</p>
                    <p><strong>Note:</strong> The correct term is "deaf" (not "death" which means the end of life).</p>
                    <p class="example"><strong>Example:</strong> "The school provided sign language interpreters for deaf students."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">nobody</span>
                    <span class="word-option">weed</span>
                    <span class="word-option">empty</span>
                    <span class="word-option">usually</span>
                    <span class="word-option">fault</span>
                    <span class="word-option">pain</span>
                    <span class="word-option">season ticket</span>
                    <span class="word-option">deaf</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #43e97b;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="nobody" onclick="selectMatch(this)">nobody</div>
                    <div class="match-item" data-word="weed" onclick="selectMatch(this)">weed</div>
                    <div class="match-item" data-word="empty" onclick="selectMatch(this)">empty</div>
                    <div class="match-item" data-word="usually" onclick="selectMatch(this)">usually</div>
                    <div class="match-item" data-word="fault" onclick="selectMatch(this)">fault</div>
                    <div class="match-item" data-word="pain" onclick="selectMatch(this)">pain</div>
                    <div class="match-item" data-word="season ticket" onclick="selectMatch(this)">season ticket</div>
                    <div class="match-item" data-word="deaf" onclick="selectMatch(this)">deaf</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: What does "nobody" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Many people</div>
                    <div class="option" onclick="selectOption(this, true)">No person; not anyone</div>
                    <div class="option" onclick="selectOption(this, false)">Somebody important</div>
                    <div class="option" onclick="selectOption(this, false)">A famous person</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: What is "weed" in informal language?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A type of flower</div>
                    <div class="option" onclick="selectOption(this, true)">Slang for marijuana</div>
                    <div class="option" onclick="selectOption(this, false)">A garden tool</div>
                    <div class="option" onclick="selectOption(this, false)">A cleaning product</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: What does "empty" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Completely full</div>
                    <div class="option" onclick="selectOption(this, true)">Containing nothing</div>
                    <div class="option" onclick="selectOption(this, false)">Partially filled</div>
                    <div class="option" onclick="selectOption(this, false)">Overflowing</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: What does "usually" indicate?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Something that never happens</div>
                    <div class="option" onclick="selectOption(this, true)">What normally or typically happens</div>
                    <div class="option" onclick="selectOption(this, false)">A rare occurrence</div>
                    <div class="option" onclick="selectOption(this, false)">An unexpected event</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: What is a "fault" in personal context?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A compliment</div>
                    <div class="option" onclick="selectOption(this, true)">Responsibility for a mistake</div>
                    <div class="option" onclick="selectOption(this, false)">A success</div>
                    <div class="option" onclick="selectOption(this, false)">An achievement</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: What is "pain"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A feeling of happiness</div>
                    <div class="option" onclick="selectOption(this, true)">Physical suffering or discomfort</div>
                    <div class="option" onclick="selectOption(this, false)">A type of medicine</div>
                    <div class="option" onclick="selectOption(this, false)">A relaxing sensation</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: What is a "season ticket"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A ticket for one event only</div>
                    <div class="option" onclick="selectOption(this, true)">A ticket for multiple events over time</div>
                    <div class="option" onclick="selectOption(this, false)">A free ticket</div>
                    <div class="option" onclick="selectOption(this, false)">A discounted ticket for students</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: What does "deaf" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Unable to see</div>
                    <div class="option" onclick="selectOption(this, true)">Unable to hear</div>
                    <div class="option" onclick="selectOption(this, false)">Unable to speak</div>
                    <div class="option" onclick="selectOption(this, false)">Unable to walk</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: Which sentence uses "nobody" correctly?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">"Nobody of my friends came to the party"</div>
                    <div class="option" onclick="selectOption(this, true)">"Nobody was in the office when I arrived"</div>
                    <div class="option" onclick="selectOption(this, false)">"I saw nobody people at the store"</div>
                    <div class="option" onclick="selectOption(this, false)">"Nobody the teacher gave us homework"</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: What would be described as "empty"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A crowded room</div>
                    <div class="option" onclick="selectOption(this, true)">A glass with no liquid in it</div>
                    <div class="option" onclick="selectOption(this, false)">A full parking lot</div>
                    <div class="option" onclick="selectOption(this, false)">A busy street</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "nobody", text: "No person; not anyone" },
            { meaning: "weed", text: "Slang term for marijuana" },
            { meaning: "empty", text: "Containing nothing" },
            { meaning: "usually", text: "Under normal conditions; generally" },
            { meaning: "fault", text: "Responsibility for a mistake" },
            { meaning: "pain", text: "Physical suffering or discomfort" },
            { meaning: "season ticket", text: "Ticket for multiple events over time" },
            { meaning: "deaf", text: "Unable to hear" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "There was <input type='text' class='fill-blank' data-answer='nobody' placeholder='answer'> at home when I arrived.", answer: "nobody" },
            { text: "Some states have legalized the recreational use of <input type='text' class='fill-blank' data-answer='weed' placeholder='answer'>.", answer: "weed" },
            { text: "The bottle was completely <input type='text' class='fill-blank' data-answer='empty' placeholder='answer'> after he drank all the water.", answer: "empty" },
            { text: "I <input type='text' class='fill-blank' data-answer='usually' placeholder='answer'> have coffee with breakfast every morning.", answer: "usually" },
            { text: "It wasn't my <input type='text' class='fill-blank' data-answer='fault' placeholder='answer'> that we missed the train.", answer: "fault" },
            { text: "She felt a sharp <input type='text' class='fill-blank' data-answer='pain' placeholder='answer'> in her back after lifting the heavy box.", answer: "pain" },
            { text: "He bought a <input type='text' class='fill-blank' data-answer='season ticket' placeholder='answer'> for all the home games of his favorite football team.", answer: "season ticket" },
            { text: "The school provided sign language interpreters for <input type='text' class='fill-blank' data-answer='deaf' placeholder='answer'> students.", answer: "deaf" },
            { text: "The classroom was <input type='text' class='fill-blank' data-answer='empty' placeholder='answer'> during the summer break.", answer: "empty" },
            { text: "<input type='text' class='fill-blank' data-answer='nobody' placeholder='answer'> knew the answer to the difficult question.", answer: "nobody" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
