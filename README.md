# futuremirror
cd C:\futuremirror

@"
import streamlit as st
import plotly.graph_objects as go
from datetime import datetime
import json
import os

st.set_page_config(page_title="NeuroSphere AI", page_icon="🧠", layout="wide")

st.title("🧠 NeuroSphere AI")
st.markdown("**Your Eternal Second Brain for Real Life**")

DATA_FILE = "neurosphere_data.json"

def load_data():
    if os.path.exists(DATA_FILE):
        try:
            with open(DATA_FILE, "r") as f:
                return json.load(f)
        except:
            return {"profile": {}, "memories": [], "chat_history": []}
    return {"profile": {}, "memories": [], "chat_history": []}

def save_data(data):
    with open(DATA_FILE, "w") as f:
        json.dump(data, f, indent=2)

data = load_data()

if 'profile' not in st.session_state: st.session_state.profile = data.get("profile", {})
if 'memories' not in st.session_state: st.session_state.memories = data.get("memories", [])
if 'chat_history' not in st.session_state: st.session_state.chat_history = data.get("chat_history", [])

with st.sidebar:
    st.title("🧠 NeuroSphere")
    st.info("💡 Running in **Offline Mode**")
    with st.expander("Core Features", expanded=True):
        pages = ["🏠 Dashboard", "🧬 Decision DNA", "💬 Digital Twin Chat", "📦 Memory Vault"]
    with st.expander("Advanced", expanded=False):
        pages.extend(["🔮 Future Simulator", "⚖️ Tradeoff Analyzer", "😟 Regret Predictor"])
    page = st.radio("Navigate", pages, label_visibility="collapsed")

def auto_save():
    data = {"profile": st.session_state.profile, "memories": st.session_state.memories, "chat_history": st.session_state.chat_history}
    save_data(data)

if page == "🏠 Dashboard":
    st.header("🌟 Life Dashboard")
    categories = ['Income', 'Learning', 'Freedom', 'Happiness', 'Growth', 'Risk']
    values = [85, 92, 78, 88, 90, 65]
    fig = go.Figure(go.Scatterpolar(r=values, theta=categories, fill='toself'))
    fig.update_layout(title="Life Radar", polar=dict(radialaxis=dict(visible=True, range=[0,100])))
    st.plotly_chart(fig, use_container_width=True)

elif page == "🧬 Decision DNA":
    st.header("🧬 Decision DNA Engine")
    with st.form("dna_form"):
        name = st.text_input("Name")
        skills = st.text_area("Skills")
        interests = st.text_area("Interests")
        if st.form_submit_button("Save Profile"):
            st.session_state.profile = {"name":name, "skills":skills, "interests":interests}
            auto_save()
            st.success("Profile Saved!")

elif page == "💬 Digital Twin Chat":
    st.header("💬 Digital Twin Chat - Your Second Brain")
    for msg in st.session_state.chat_history:
        st.chat_message(msg["role"]).markdown(msg["content"])
    if prompt := st.chat_input("Ask your Second Brain..."):
        st.session_state.chat_history.append({"role": "user", "content": prompt})
        with st.chat_message("user"): st.markdown(prompt)
        reply = "I remember this from your memories and profile. This aligns with your goal of becoming better at AI/ML. What would you like to plan next?"
        st.session_state.chat_history.append({"role": "assistant", "content": reply})
        with st.chat_message("assistant"): st.markdown(reply)
        auto_save()

elif page == "📦 Memory Vault":
    st.header("📦 Memory Vault")
    note = st.text_area("New Memory / Idea / Document")
    if st.button("💾 Save"):
        st.session_state.memories.append({"time": str(datetime.now())[:16], "content": note})
        auto_save()
        st.success("Saved to your Eternal Brain!")
    for m in st.session_state.memories[::-1]:
        st.write(f"**{m['time']}** — {m['content']}")

st.sidebar.success("✅ Fully Working Offline Mode")
"@ | Out-File -FilePath app.py -Encoding utf8


cd C:\futuremirror
python -m streamlit run app.py
