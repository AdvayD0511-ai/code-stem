# Please enter pip install flask and python app.py in the console




from flask import Flask, request, render_template_string, jsonify, send_from_directory

app = Flask(__name__)

# --- Single Competition Question ---
QUESTION = {
    "id": 1,
    "videoFile": "child-littering-incident.mp4",
    "question": "What did the child do wrong in the video?",
    "choices": {
        "a": "He threw trash on the ground",
        "b": "He helped clean the park",
        "c": "He recycled the bottle"
    },
    "correct": "a",
    "explanation": "Throwing trash on the ground is wrong — we should always use bins to keep our environment clean."
}


# --- Serve the video file ---
@app.route("/video/<filename>")
def serve_video(filename):
    return send_from_directory(".", filename)


# --- Main Page ---
@app.route("/")
def index():
    q = QUESTION
    html = f"""
    <!DOCTYPE html>
    <html>
    <head>
        <title>Right vs Wrong </title>
        <style>
            body {{
                font-family: 'Poppins', Arial, sans-serif;
                background-color: Alice Blue ;
                margin: 0;
                padding: 0;
                display: flex;
                flex-direction: column;
                align-items: center;
            }}
            header {{
                background-color: #0284c7;
                color: white;
                text-align: center;
                width: 100%;
                padding: 20px 0;
            }}
            main {{
                width: 80%;
                margin-top: 30px;
                display: flex;
                justify-content: space-between;
                gap: 20px;
            }}
            .video, .quiz {{
                flex: 1;
                background: white;
                padding: 20px;
                border-radius: 12px;
                box-shadow: 0 2px 6px rgba(0,0,0,0.15);
            }}
            video {{
                width: 100%;
                border-radius: 10px;
                margin-bottom: 10px;
            }}
            button {{
                background-color: #16a34a;
                color: white;
                padding: 10px 18px;
                border: none;
                border-radius: 8px;
                cursor: pointer;
                font-size: 16px;
            }}
            button:hover {{
                background-color: #15803d;
            }}
            #feedback {{
                margin-top: 12px;
                font-weight: bold;
            }}
        </style>
    </head>
    <body>
        <header>
            <h1>🏆 Right vs Wrong Competition</h1>
            <h3>Team 127 Code JPGUF</h3>
        </header>

        <main>
            <div class="video">
                <h2> Watch Carefully:</h2>
                <video controls>
                    <source src="/video/{q['videoFile']}" type="video/mp4">
                    Your browser does not support the video tag.
                </video>
            </div>

            <div class="quiz">
                <h2> {q['question']}</h2>
                <form id="quizForm">
                    <input type="hidden" name="id" value="{q['id']}">
                    {"".join([f"<p><input type='radio' name='choice' value='{key}'> {val}</p>" for key,val in q['choices'].items()])}
                    <button type="submit">Submit Answer</button>
                </form>
                <div id="feedback"></div>
            </div>
        </main>

        <script>
        const form = document.getElementById('quizForm');
        form.addEventListener('submit', async (e) => {{
            e.preventDefault();
            const formData = new FormData(form);
            const res = await fetch('/check', {{
                method: 'POST',
                headers: {{ 'Content-Type': 'application/json' }},
                body: JSON.stringify(Object.fromEntries(formData))
            }});
            const data = await res.json();
            const fb = document.getElementById('feedback');
            if (data.correct) {{
                fb.innerHTML = " Correct! " + data.explanation;
                fb.style.color = "green";
            }} else {{
                fb.innerHTML = " Wrong. " + data.explanation;
                fb.style.color = "red";
            }}
        }});
        </script>
    </body>
    </html>
    """
    return render_template_string(html)



@app.route("/check", methods=["POST"])
def check_answer():
    data = request.get_json()
    choice = data.get("choice")
    correct = (choice == QUESTION["correct"])
    return jsonify({
        "correct": correct,
        "explanation": QUESTION["explanation"]
    })


if __name__ == "__main__":
    app.run(debug=False)
