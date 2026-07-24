# final-project-

import os
import matplotlib.pyplot as plt
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
import numpy as np
import pandas as pd
import tkinter as tk
from tkinter import filedialog, messagebox


class ECGMonitorApp:

    def __init__(self, root):
        self.root = root
        self.root.title(
            "Biomedical ECG Monitor & Health Analyzer - Zineb Baba"
        )
        self.root.geometry("900x650")
        self.root.configure(bg="#f1f5f9")

        # Core variables
        self.canvas = None
        self.fig, self.ax = plt.subplots(figsize=(7, 3.5), dpi=100)
        self.fig.patch.set_facecolor("#ffffff")

        # Generate sample dataset if no file is selected
        self.generate_sample_data()

        # Build application UI
        self.create_widgets()

    def generate_sample_data(self):
        """Generates a synthetic ECG dataset locally for quick testing."""
        if not os.path.exists("sample_ecg.csv"):
            time = np.linspace(0, 10, 1000)  # 10 seconds duration
            # Simulate synthetic ECG signal with prominent R-peaks
            ecg_signal = 0.2 * np.sin(2 * np.pi * 1.2 * time)
            for t_peak in np.arange(0.5, 10, 0.833):  # Approx. 72 BPM
                ecg_signal += 1.2 * np.exp(-(((time - t_peak) / 0.03) ** 2))

            df = pd.DataFrame({"Time": time, "ECG": ecg_signal})
            df.to_csv("sample_ecg.csv", index=False)

    def create_widgets(self):
        # 1. Header and Title Area
        header_frame = tk.Frame(self.root, bg="#003366", height=70)
        header_frame.pack(fill=tk.X)

        title_label = tk.Label(
            header_frame,
            text="Biomedical ECG Monitor & Signal Analyzer",
            font=("Helvetica", 16, "bold"),
            fg="white",
            bg="#003366",
            pady=15,
        )
        title_label.pack()

        subtitle_label = tk.Label(
            header_frame,
            text="Developed by Zineb Baba | BME Portfolio Project",
            font=("Helvetica", 9, "italic"),
            fg="#20B2AA",
            bg="#003366",
        )
        subtitle_label.place(relx=0.98, rely=0.7, anchor="e")

        # 2. Application Body (Left Sidebar + Plotting Area)
        body_frame = tk.Frame(self.root, bg="#f1f5f9")
        body_frame.pack(fill=tk.BOTH, expand=True, padx=15, pady=15)

        # Left Sidebar
        sidebar = tk.Frame(body_frame, bg="white", width=220, bd=1, relief=tk.SOLID)
        sidebar.pack(side=tk.LEFT, fill=tk.Y, padx=(0, 15))

        load_btn = tk.Button(
            sidebar,
            text="📁 Load ECG Data (.csv)",
            font=("Helvetica", 11, "bold"),
            bg="#20B2AA",
            fg="white",
            activebackground="#17a2b8",
            activeforeground="white",
            relief=tk.FLAT,
            padx=10,
            pady=10,
            command=self.load_file,
        )
        load_btn.pack(fill=tk.X, padx=15, pady=20)

        info_box = tk.Label(
            sidebar,
            text="📋 Instructions:\n\n1. Click 'Load ECG Data'\n2. Choose a CSV file\n3. View signal & BPM metrics automatically.",
            font=("Helvetica", 9),
            bg="#f8fafc",
            fg="#475569",
            justify=tk.LEFT,
            wraplength=180,
            bd=1,
            relief=tk.RIDGE,
            padx=10,
            pady=10,
        )
        info_box.pack(fill=tk.X, padx=15, pady=10)

        # Main Plot Area
        main_content = tk.Frame(body_frame, bg="#f1f5f9")
        main_content.pack(side=tk.RIGHT, fill=tk.BOTH, expand=True)

        self.plot_frame = tk.Frame(
            main_content, bg="white", bd=1, relief=tk.SOLID
        )
        self.plot_frame.pack(fill=tk.BOTH, expand=True, pady=(0, 15))

        # 3. Metrics and Cards Panel
        metrics_frame = tk.Frame(main_content, bg="#f1f5f9")
        metrics_frame.pack(fill=tk.X)

        # BPM Metric Card
        card1 = tk.Frame(metrics_frame, bg="white", bd=1, relief=tk.SOLID)
        card1.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=(0, 5))

        tk.Label(
            card1,
            text="Heart Rate (BPM)",
            font=("Helvetica", 10, "bold"),
            fg="#64748b",
            bg="white",
        ).pack(pady=(5, 0))
        self.bpm_label = tk.Label(
            card1,
            text="--",
            font=("Helvetica", 22, "bold"),
            fg="#003366",
            bg="white",
        )
        self.bpm_label.pack(pady=(0, 5))

        # Status Card
        card2 = tk.Frame(metrics_frame, bg="white", bd=1, relief=tk.SOLID)
        card2.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=5)

        tk.Label(
            card2,
            text="Status",
            font=("Helvetica", 10, "bold"),
            fg="#64748b",
            bg="white",
        ).pack(pady=(5, 0))
        self.status_label = tk.Label(
            card2,
            text="Awaiting Data",
            font=("Helvetica", 12, "bold"),
            fg="#64748b",
            bg="white",
        )
        self.status_label.pack(pady=(5, 5))

        # Signal Quality Card
        card3 = tk.Frame(metrics_frame, bg="white", bd=1, relief=tk.SOLID)
        card3.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=(5, 0))

        tk.Label(
            card3,
            text="Signal Quality",
            font=("Helvetica", 10, "bold"),
            fg="#64748b",
            bg="white",
        ).pack(pady=(5, 0))
        self.quality_label = tk.Label(
            card3,
            text="Ready",
            font=("Helvetica", 12, "bold"),
            fg="#20B2AA",
            bg="white",
        )
        self.quality_label.pack(pady=(5, 5))

    def load_file(self):
        file_path = filedialog.askopenfilename(
            filetypes=[("CSV Files", "*.csv")]
        )
        if not file_path:
            return

        try:
            data = pd.read_csv(file_path)
            if "Time" not in data.columns or "ECG" not in data.columns:
                messagebox.showerror(
                    "Error", "CSV file must contain 'Time' and 'ECG' columns."
                )
                return

            time = data["Time"].values
            ecg = data["ECG"].values

            # Render ECG waveform
            self.plot_ecg(time, ecg)

            # Analyze signal and calculate heart rate metrics
            self.analyze_signal(time, ecg)

        except Exception as e:
            messagebox.showerror("Error", f"Could not process file:\n{e}")

    def plot_ecg(self, time, ecg):
        self.ax.clear()
        self.ax.plot(time, ecg, color="#e63946", linewidth=1.2, label="ECG Signal")
        self.ax.set_title(
            "Real-time ECG Waveform Simulation",
            fontsize=11,
            fontweight="bold",
            color="#003366",
        )
        self.ax.set_xlabel("Time (seconds)", fontsize=9)
        self.ax.set_ylabel("Voltage (mV)", fontsize=9)
        self.ax.grid(True, linestyle="--", alpha=0.5)
        self.ax.legend(loc="upper right", fontsize=8)

        if self.canvas:
            self.canvas.get_tk_widget().destroy()

        self.canvas = FigureCanvasTkAgg(self.fig, master=self.plot_frame)
        self.canvas.draw()
        self.canvas.get_tk_widget().pack(fill=tk.BOTH, expand=True)

    def analyze_signal(self, time, ecg):
        """Simple algorithm to detect R-peaks and compute Heart Rate (BPM)."""
        # Peak detection thresholding
        threshold = np.max(ecg) * 0.7
        peaks = []
        for i in range(1, len(ecg) - 1):
            if (
                ecg[i] > threshold
                and ecg[i] > ecg[i - 1]
                and ecg[i] > ecg[i + 1]
            ):
                if len(peaks) == 0 or (time[i] - time[peaks[-1]]) > 0.4:
                    peaks.append(i)

        if len(peaks) > 1:
            rr_intervals = np.diff(time[peaks])
            avg_rr = np.mean(rr_intervals)
            bpm = int(60 / avg_rr)

            self.bpm_label.config(text=f"{bpm}")

            if 60 <= bpm <= 100:
                self.status_label.config(text="NORMAL", fg="#28c940")
            elif bpm < 60:
                self.status_label.config(text="BRADYCARDIA", fg="#ffbd2e")
            else:
                self.status_label.config(text="TACHYCARDIA", fg="#ff5f57")

            self.quality_label.config(text="EXCELLENT", fg="#20B2AA")
        else:
            self.bpm_label.config(text="N/A")
            self.status_label.config(text="Low Data", fg="#64748b")


# Execute Application
if __name__ == "__main__":
    root = tk.Tk()
    app = ECGMonitorApp(root)
    root.mainloop()
