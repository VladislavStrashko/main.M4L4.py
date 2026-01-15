# main.M4L4.py
#Импорт
from flask import Flask, render_template,request, redirect



app = Flask(__name__)

#Запуск страницы с контентом
@app.route('/', methods = ['POST'])
def index():
    return render_template('index.html')


#Динамичные скиллы
@app.route('/', methods=['POST'])
def process_form():
    button_python = request.form.get('button_python')
    button_discord = request.form.get('button_discord')
    


    email = request.form.get('email')
    text = request.form.get('text')



    if email and text:
        with open("feedback.txt", "a", encoding="utf-8") as f:

            f.write(f"Email: {email}\n")
            f.write(f"Комментарий: {text}\n")
            f.write("{'-'*40}\n")

        return redirect('/')


    return render_template('index.html',
                           button_python=button_python,
                           button_discord=button_discord
                           
                           )

if __name__ == "__main__":
    app.run(debug=True)
