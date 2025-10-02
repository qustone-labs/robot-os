# Qustone: Open-Source Robot Platform

Qustone is an experimental open-source robotics project designed to make **dual-arm, mobile manipulation** accessible to hobbyists, students, and researchers.  
Inspired by [XLeRobot](https://github.com/Vector-Wangel/XLeRobot), Qustone combines **affordable hardware**, **3D-printed parts**, **simulation environments**, and **AI-powered control** via Hugging Face’s [LeRobot](https://huggingface.co/lerobot) library.

---

## 🚀 Features
- **Simulation**: Run Qustone in [ManiSkill](https://maniskill.readthedocs.io) before touching hardware.
- **Teleoperation**: Control with keyboard, Xbox controller, or Joy-Con.
- **Hardware Design**: 3D printable arms, mounts, and low-cost components.
- **AI Integration**: Plug into LeRobot for imitation learning, reinforcement learning, and vision-language-action tasks.
- **Education Ready**: Designed for classrooms, hobby labs, and solo builders.

---

## 📦 Project Layout
qustone/
hardware/    # CAD, STL files, Bill of Materials (BOM)
simulation/  # URDFs, ManiSkill environments
software/    # Robot definitions, models, and teleop demos
web_control/ # Optional browser-based teleop interface
docs/        # Documentation (Sphinx + ReadTheDocs)

---

## 🔧 Quick Start (Simulation)

### 1. Create environment
conda create -y -n qustone python=3.11
conda activate qustone

### 2. Install dependencies
pip install mani-skill pygame rerun-sdk

### 3. Run a test simulation
python -m mani_skill.examples.demo_random_action \
    -e "ReplicaCAD_SceneManipulation-v1" --render-mode="human"

### If the window opens and you see random robot motion, your sim setup works ✅.

🛠 Next Steps

Add your robot URDF under simulation/maniskill/
Create your teleop script in software/examples/
Document your BOM in hardware/bom/

📖 License
This project is licensed under the Apache License 2.0 – see LICENSE for details.

📖 License

This project is licensed under the Apache License 2.0 – see LICENSE for details.

🤝 Contributing
Contributions are welcome! Feel free to open issues, suggest features, or fork and build your own variation of Qustone.