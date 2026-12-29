# Alejandro Pulido Sánchez

**Computer Engineer | AI, ML & Computer Vision | FOTA & Software Validation**

My professional experience spans automotive firmware/software validation (FOTA, HIL, CI/CD) and data engineering. I hold a B.Sc. in Computer Engineering (Computing specialization) and I am currently focused on transitioning into Artificial Intelligence, Machine Learning, and Computer Vision roles.

### Tech Stack
* **Languages:** Python, C++, C, SQL, Bash.
* **AI & Data:** PyTorch (CUDA), OpenCV, ONNX, Scikit-learn, Pandas, NumPy, FAISS, Ollama, LangChain, Snowflake.
* **Systems & Tools:** Linux, Git, GitLab CI/CD, ADB, CAN Bus, Automated Testing.

### Current Focus
Building applied AI/ML, computer vision, and low-latency inference systems.

### Featured Projects

<table bordercolor="#30363d">
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AlePulSan/hft-ipc-bridge">hft-ipc-bridge</a></b><br><br>
      Low-level HFT pipeline separating logic from execution. Python handles the ML vectorization and writes live market data to a Windows shared memory block (mmap). A static C++ binary reads the RAM and executes ONNX predictions on a single CPU thread to minimize I/O latency.<br><br>
      <i>C++ • Python • ONNX • Shared Memory (IPC) • XGBoost</i>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AlePulSan/hft-ipc-bridge">
        <img src="https://raw.githubusercontent.com/AlePulSan/hft-ipc-bridge/main/assets/hft_engine.png" width="100%" alt="HFT IPC Bridge Execution">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AlePulSan/concurrent_quant_rag">Concurrent Quant RAG Engine</a></b><br><br>
      An asynchronous RAG engine built for quantitative extraction of financial documents. Strictly decouples narrative semantic search (FAISS) from hard numerical extraction to ground responses and reduce LLM hallucinations.<br><br>
      <i>Python • FAISS • Ollama • Streamlit • Asyncio</i>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AlePulSan/concurrent_quant_rag">
        <img src="https://raw.githubusercontent.com/AlePulSan/concurrent_quant_rag/main/assets/snapshot.png" width="100%" alt="Concurrent Quant RAG Engine Snapshot">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AlePulSan/JellyFlow-engine">Real-Time Physics Simulator (JellyFlow)</a></b><br><br>
      A hybrid computer vision engine built to simulate optical fluid physics and real-time refraction. Strictly decouples OpenCV's CPU processing from heavy tensor math handled by PyTorch/CUDA.<br><br>
      <i>Python • PyTorch (CUDA) • OpenCV</i>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AlePulSan/JellyFlow-engine">
        <img src="https://raw.githubusercontent.com/AlePulSan/JellyFlow-engine/main/assets/JellyFlow.gif" width="100%" alt="JellyFlow Demo">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AlePulSan/Data-Mining-Systems">Data-Mining-Systems</a></b><br><br>
      Technical repository focused on data mining and machine learning engineering. Features implementations of fundamental algorithms, modular processing pipelines, density-based clustering, and convolutional architectures.<br><br>
      <i>Python • Scikit-Learn • PyTorch • Pandas</i>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AlePulSan/Data-Mining-Systems">
        <img src="cluster.png" width="100%" alt="Data Mining Systems Visualization">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/AlePulSan/Machine-Learning-Algorithmic-Foundations">Machine-Learning-Algorithmic-Foundations</a></b><br><br>
      Applied algorithmic foundations. Development of analytical and predictive models, including information theory applied to decision trees, parametric discretization, and custom implementations of multi-layer perceptrons and support vector machines.<br><br>
      <i>Python • NumPy • SciPy • Matplotlib</i>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/AlePulSan/Machine-Learning-Algorithmic-Foundations">
        <img src="nn.png" width="100%" alt="Machine Learning Foundations Visualization">
      </a>
    </td>
  </tr>
</table>
