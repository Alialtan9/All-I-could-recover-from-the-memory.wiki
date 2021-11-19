Welcome to the All-I-could-recover-from-the-memory wiki!

"""

File: project.py
-----------------
This program is an empty program for your final project.  Update this comment
with a summary of your program!
"""
from graphics import Canvas
from PIL import ImageTk
from playsound import playsound
import time

CANVAS_WIDTH, CANVAS_HEIGHT = 754, 492

bity = CANVAS_HEIGHT / 10
bitx = CANVAS_WIDTH / 10

def main():
    canvas = Canvas(CANVAS_WIDTH, CANVAS_HEIGHT)
    canvas.set_canvas_title("Cafe Neko")
    canvas.set_canvas_background_color("burlywood2")

    playsound('kedi/videoplayback.au', block=False)

    question = "卩ㄥ乇卂丂乇  匚ㄥ丨匚Ҝ  ㄖ几  ㄒ卄乇  匚ㄖ千千乇乇  ㄚㄖㄩ  山ㄖㄩㄥᗪ  ㄥ丨Ҝ乇  ㄒㄖ  乇几ﾌㄖㄚ!"

    lattetxt, filteredtxt, morningtxt = '爪乇ㄖ山丨匚卂几ㄖ  ㄥ卂ㄒㄒ乇', '卩ㄖ山乇尺千ㄩㄥ  千丨ㄥㄒ乇尺乇ᗪ', '山卄丨丂Ҝㄚ  爪ㄖ尺几丨几Ꮆ'

    while True:
        cover = new_cover(canvas)

        img = canvas.create_image(2.5 * bitx, 2.43 * bity, "kedi/poosheen.png")

        lattetxt_box, filteredtxt_box, morningtxt_box = new_question(canvas, question, lattetxt, filteredtxt, morningtxt)




        poisson_jaune = canvas.create_text(5 * bitx, 2 * bity, "ᄃﾑｷ乇  刀乇ズの")
        canvas.set_font(poisson_jaune, 'Helvetica', 50)
        canvas.set_color(poisson_jaune, 'white')



        canvas.wait_for_click()

        clicked_answer = get_clicked_answer(canvas, [lattetxt, lattetxt_box], [filteredtxt, filteredtxt_box,], [morningtxt, morningtxt_box])

        print(clicked_answer)

        if clicked_answer == morningtxt:
            canvas.set_color(morningtxt_box, 'green')
            playsound('kedi/coffeesound.au', block=False)
            animate(canvas, clicked_answer)



        elif clicked_answer == filteredtxt:
            canvas.set_color(filteredtxt_box, 'green')
            playsound('kedi/coffeesound.au', block=False)
            animate(canvas, clicked_answer)


        elif clicked_answer == lattetxt:
            canvas.set_color(lattetxt_box, 'green')
            playsound('kedi/coffeesound.au', block=False)
            animate(canvas, clicked_answer)



        canvas.update()
        time.sleep(0.7)

        canvas.mainloop()


def get_clicked_answer(canvas, lattetxt_list, morningtxt_list, filteredtxt_list):
    o = canvas.find_overlapping(canvas.get_mouse_x(), canvas.get_mouse_y(),
                                canvas.get_mouse_x(), canvas.get_mouse_y())
    for obj in o:
        if obj == lattetxt_list[1]:
            return lattetxt_list[0]
        elif obj == morningtxt_list[1]:
            return morningtxt_list[0]
        elif obj == filteredtxt_list[1]:
            return filteredtxt_list[0]

def get_clicked_answers(canvas, complete_list):
    e = canvas.find_overlapping(canvas.get_mouse_x(), canvas.get_mouse_y(),
                                canvas.get_mouse_x(), canvas.get_mouse_y())
    for obu in e:
        if obu == complete_list[1]:
            return complete_list[0]



def new_cover(canvas):
    cover = canvas.create_rectangle(0, 0, canvas.get_canvas_width(), canvas.get_canvas_height())
    canvas.set_color(cover, "burlywood2")
    canvas.set_outline_color(cover, '')
    return cover



def new_question(canvas, question, lattetxt, filteredtxt, morningtxt):
    question_box = canvas.create_text(5 * bitx, 6 * bity, question)
    canvas.set_font(question_box, 'Helvetica', 15)
    canvas.set_color(question_box, 'white')

    lattetxt_box = canvas.create_rectangle(bitx, 7 * bity, 4 * bitx, 8 * bity)
    canvas.set_color(lattetxt_box, 'white')
    lattetext = create_text(canvas, lattetxt_box, lattetxt)
    canvas.set_color(lattetext, "burlywood2")


    filteredtxt_box = canvas.create_rectangle(6 * bitx, 7 * bity, 9 * bitx, 8 * bity)
    canvas.set_color(filteredtxt_box, 'white')
    filteredtext = create_text(canvas, filteredtxt_box, filteredtxt)
    canvas.set_color(filteredtext, "burlywood2")


    morningtxt_box = canvas.create_rectangle(bitx * 3.5, 9 * bity, bitx * 6.5, bity * 9.9)
    canvas.set_color(morningtxt_box, 'white')
    morningtext = create_text(canvas, morningtxt_box, morningtxt)
    canvas.set_color(morningtext, "burlywood2")

    return lattetxt_box, filteredtxt_box, morningtxt_box

def get_center(canvas, obj):
    return canvas.get_left_x(obj) + canvas.get_width(obj) // 2, canvas.get_top_y(obj) + canvas.get_height(obj) // 2



def create_text(canvas, obj, text):
    question_text_x, question_text_y = get_center(canvas, obj)
    text_obj = canvas.create_text(question_text_x, question_text_y, text)
    return text_obj

def animate(canvas, clicked_answer):
    shot, cookie_button, complete = '乇乂ㄒ尺卂 丂卄ㄖㄒ', 'ᄃののズﾉ乇', '匚ㄖ爪卩ㄥ乇ㄒ乇  卩ㄩ尺匚卄卂丂乇'

    paper = canvas.create_rectangle(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)
    canvas.set_color(paper, "burlywood2")

    topping = canvas.create_text(5 * bitx, 2 * bity, "卩ㄥ乇卂丂乇  爪ㄖᗪ丨千ㄚ  ㄚㄖㄩ尺  ㄖ山几  匚ㄖ千千乇乇!")
    canvas.set_font(topping, 'Helvetica', 20)
    canvas.set_color(topping, 'white')

    glass = canvas.create_rectangle(4 * bitx, 5 * bity, 6 * bitx, 8.3 * bity)
    canvas.set_color(glass, "light cyan")

    cup_cover = canvas.create_oval(4 * bitx, 4 * bity, 6 * bitx, 6 * bity)
    canvas.set_color(cup_cover, "light cyan")

    straw = canvas.create_rectangle(4.9 * bitx, 3 * bity, 5.1 * bitx, 7.5 * bity)
    canvas.set_color(straw, "dark sea green")


    for fill in range(3):
        coffee = canvas.create_rectangle(4.3 * bitx, (7 - fill) * bity, 5.7 * bitx, 8 * bity)
        canvas.set_color(coffee, "bisque2")
        canvas.update()
        time.sleep(1.60)

    logo = canvas.create_rectangle(4 * bitx, 6 * bity, 6 * bitx, 7 * bity)
    canvas.set_color(logo, "dark sea green")

    cookie_button_box = canvas.create_rectangle(7 * bitx, 6 * bity, 9 * bitx, 8 * bity)
    canvas.set_color(cookie_button_box, "white")
    cookie_buttontxt = create_text(canvas, cookie_button_box, cookie_button)
    canvas.set_color(cookie_buttontxt, "burlywood2")

    shot_box = canvas.create_rectangle(1 * bitx, 6 * bity, 3 * bitx, 8 * bity)
    canvas.set_color(shot_box, "white")
    shottxt = create_text(canvas, shot_box, shot)
    canvas.set_color(shottxt, "burlywood2")

    complete_box = canvas.create_rectangle(3 * bitx, 9 * bity, 7 * bitx, 9.8 * bity)
    canvas.set_color(complete_box, "white")
    completetxt = create_text(canvas, complete_box, complete)
    canvas.set_color(completetxt, "burlywood2")

    canvas.wait_for_click()

    clicked_answerss = get_clicked_answer(canvas, [shot, shot_box], [cookie_button, cookie_button_box], [complete, complete_box])

    if clicked_answerss == shot:
        playsound('kedi/coffeesound.au', block=False)
        for fill in range(3):
            xtra = canvas.create_rectangle(4.3 * bitx, (7 - fill) * bity, 5.7 * bitx, 8 * bity)
            canvas.set_color(xtra, "tan4")
            canvas.update()
            time.sleep(1.6)
        xtralogo = canvas.create_rectangle(4 * bitx, 6 * bity, 6 * bitx, 7 * bity)
        canvas.set_color(xtralogo, "dark sea green")

        completee = '匚ㄖ爪卩ㄥ乇ㄒ乇  卩ㄩ尺匚卄卂丂乇'

        completee_box = canvas.create_rectangle(3 * bitx, 9 * bity, 7 * bitx, 9.8 * bity)
        canvas.set_color(completee_box, "white")
        completeetxt = create_text(canvas, completee_box, completee)
        canvas.set_color(completeetxt, "burlywood2")

        canvas.wait_for_click()

        clicked_answersss = get_clicked_answers(canvas, [completee, completee_box])

        if clicked_answersss == completee:
            cover = new_cover(canvas)
            pprint = canvas.create_image(5 * bitx, 5 * bity, "kedi/cookiecat.png")
            finaltxtt = canvas.create_text(5 * bitx, 2 * bity, "乇刀ﾌのﾘ   ﾘのひ尺   ᄃのｷｷ乇乇!")
            canvas.set_font(finaltxtt, 'Helvetica', 40)
            canvas.set_color(finaltxtt, "white")
            purchasetxtt = canvas.create_text(5 * bitx, 4 * bity, "ㄒㄖㄒ卂ㄥ卂爪ㄖㄩ几ㄒ ㄒㄖ 卩卂ㄚ: 8.75 (6.25 + 2.50)")
            canvas.set_font(purchasetxtt, 'Helvetica', 20)
            canvas.set_color(purchasetxtt, "white")



    elif clicked_answerss == cookie_button:
        cover = new_cover(canvas)
        cimg = canvas.create_image(1.5 * bitx, 0.3 * bity, "kedi/cookie.png")
        completee = '匚ㄖ爪卩ㄥ乇ㄒ乇  卩ㄩ尺匚卄卂丂乇'



        completee_box = canvas.create_rectangle(3 * bitx, 9 * bity, 7 * bitx, 9.8 * bity)
        canvas.set_color(completee_box, "white")
        completeetxt = create_text(canvas, completee_box, completee)
        canvas.set_color(completeetxt, "burlywood2")

        canvas.wait_for_click()

        clicked_answersss = get_clicked_answers(canvas, [completee, completee_box])

        if clicked_answersss == completee:
            cover = new_cover(canvas)
            pprint = canvas.create_image(5 * bitx, 5 * bity, "kedi/cookiecat.png")
            finaltxt = canvas.create_text(5 * bitx, 2 * bity, "乇刀ﾌのﾘ   ﾘのひ尺   ᄃのｷｷ乇乇!")
            canvas.set_color(finaltxt, "white")
            canvas.set_font(finaltxt, 'Helvetica', 40)
            purchasetxt = canvas.create_text(5 * bitx, 4 * bity, "ㄒㄖㄒ卂ㄥ卂爪ㄖㄩ几ㄒ ㄒㄖ 卩卂ㄚ: 9.25 (6.25 + 3.00)")
            canvas.set_font(purchasetxt, 'Helvetica', 20)
            canvas.set_color(purchasetxt, "white")

    elif clicked_answerss == complete:
        cover = new_cover(canvas)
        pprint = canvas.create_image(5 * bitx, 5 * bity, "kedi/cookiecat.png")
        finaltxt = canvas.create_text(5 * bitx, 2 * bity, "乇刀ﾌのﾘ   ﾘのひ尺   ᄃのｷｷ乇乇!")
        purchasetxt = canvas.create_text(5 * bitx, 4 * bity, "ㄒㄖㄒ卂ㄥ 卂爪ㄖㄩ几ㄒ ㄒㄖ 卩卂ㄚ: 6.25")
        canvas.set_font(finaltxt, 'Helvetica', 40)
        canvas.set_color(finaltxt, "white")
        canvas.set_font(purchasetxt, 'Helvetica', 20)
        canvas.set_color(purchasetxt, "white")







    canvas.update()


if __name__ == '__main__':
    main()











