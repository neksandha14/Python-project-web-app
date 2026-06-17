# Python project web app-A web application built using python
import streamlit as st

st.title("WELCOME TO MY AI APP")
st.header("AI,ML,AUTOMATION DEMO")

if st.button("click me!"):
    st.success("you clicked the button!")

name=st.text_input("what is your name ?")
if name:
    st.write(f"hello, {name}!")

age=st.slider("select your age", 0,100)
st.write("your age is:", age)

