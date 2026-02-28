#function to handle event
def on_button_click(b):
  with output:
    output.clear_output()   #clear the previous output
    input_text = input_text_widget.value
    major_label, sub_label,emotion_conf,hate_conf = classify_text(input_text)
    print(f'Major Label : {major_label}')

    # if sub_label == "Hate Speech" and hate_conf < 0.95:
    #   sub_label = "Neither"
    #Hate Speech is high-risk
    # False positives are worse than false negatives
    # Confidence threshold must be high
    
    print(f'Sub Label : {sub_label}')
    print(emotion_conf)
    print(hate_conf)

#attach the button at bottom
button.on_click(on_button_click)