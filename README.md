# 🧬 Independent Research: Bioinformatics & Genomic Data Analysis

Welcome to my computational biology research repository. This is where I document the bioinformatics research I have worked on independently during Grade 12, including DNA and STR analysis, research workflow setup, computational experiments, and the problems I encountered along the way.

I also record how I tested different solutions, used AI as a learning and troubleshooting tool, and learned from the process. My goal is not only to obtain results, but also to understand how scientific computing can be carried out with limited resources and technical experience.


## Research Overview

I am exploring whether older, low-cost computers can support forensic DNA data processing. I built a Linux research environment on a ten-year-old desktop with an Intel Core i7-4770 processor and 8 GB of RAM, resolved software dependency problems, and configured STRait Razor.

### Preliminary FastQC Results

| Thread setting | Processing time | Peak memory usage |
|---:|---:|---:|
| 1 | 4.50 s | 196.8 MB |
| 4 | 2.17 s | 274.8 MB |
| 8 | 2.16 s | 297.8 MB |

The recorded processing time decreased from 4.50 to 2.17 seconds at the four-thread setting, with almost no further improvement at eight. These are preliminary measurements, not proof of CPU scaling: FastQC's thread option behaves differently depending on the software version and input workload, and the cause of the observed differences remains unverified.

### Current Research Status

The Linux environment and STRait Razor configuration are working. The actual NIST PowerSeq 46GY FASTQ pilot and validation against reference data remain future work. I have not established that STR analysis results match those from a research-grade computer.

The detailed research logs and experimental commands are preserved below.

---

# 📅 Daily Research Log: August 17, 2026

## 🖥️ Research Task: Setting Up the Computational Environment

### 1. Objective

- Set up a Linux server and install Miniconda3 to manage software packages for future genomic analysis.
- Add the Bioconda and Conda-forge channels so that bioinformatics software can be installed and updated more easily.
- Create SSH keys and connect the server to GitHub so that I can securely access my research environment without repeatedly entering a password.

### 2. AI-Assisted Troubleshooting

During the setup, I encountered two major technical problems. Instead of treating the error messages as dead ends, I used an AI assistant to help me understand what was happening and suggest possible solutions.

I then tested the suggestions myself. This helped me learn how command-line tools, software installation, and remote server connections work rather than simply copying a solution.

#### Issue 01 — Downloaded the Wrong File Instead of the Installer

- **What happened:** When I used `wget`, the terminal returned an error saying `syntax error near unexpected token '<!DOCTYPE html>'`, and the installer would not run.
- **What caused it:** I had used the general Anaconda website URL instead of the direct installer link. As a result, the computer downloaded the HTML code for the webpage rather than the actual `.sh` installer file.
- **How I fixed it:** I used an AI assistant to help me check the official download links and identify the correct installer path. I then used `curl -O` to download the actual installer file, which was about 140 MB. The installation then worked normally.

#### Issue 02 — SSH Login Failed After Logging Out

- **What happened:** When I tried to reconnect to the server through SSH, I received `Permission denied (publickey,password)`.
- **What caused it:** At first, I thought there might be a problem with the SSH key or password settings. After checking the command carefully, I realized that I had typed the username incorrectly. I entered `h0du` with the number zero instead of `hodu` with the letter "o."
- **How I fixed it:** I corrected the username and ran `ssh hodu@...`. The connection worked immediately.

This was a useful reminder that troubleshooting should begin with simple possibilities before assuming that a complicated technical problem is responsible.

### 3. What I Accomplished and Learned

- **Current Status:** Miniconda is installed and working, the `(base)` environment is set up correctly, and the Bioconda and Conda-forge channels are configured for future package installation. I also successfully connected to the server through SSH.
- **What I Learned:** This setup showed me how much small details matter when working with the command line. Even one incorrect character can prevent an entire process from working.
- **Using AI Effectively:** I also learned to use AI differently. Instead of asking it to simply fix an error, I used it to explain error messages, suggest possible causes, and help me think through different solutions. I still had to test each suggestion and determine which solution actually worked.
- **Research Time:** I spent 4 hours and 57 minutes setting up the environment, troubleshooting errors, and configuring the server connection.

### 4. Reflection

One of the most important lessons from this first research session was that technical knowledge can be a barrier to scientific work.

AI was useful because it helped me understand unfamiliar Linux commands and error messages while I was building the research environment. However, the process also showed me that AI is most useful when I understand and test its suggestions rather than simply accepting them.

I am also grateful to the researchers and developers who created STRait Razor, Ubuntu, and the other open-source tools I used. Their work made it possible for me to explore bioinformatics independently using equipment I already had.

---

# 📅 Daily Research Log: August 19, 2026

## 🔬 Research Task: System Setup, Troubleshooting, and STRait Razor Testing

### 1. Objective

- Document the hardware specifications of the older computer so I could establish a baseline for later performance testing.
- Fix installation and package-management problems in Ubuntu that were preventing the system from working properly.
- Test STRait Razor with different input files to better understand how the program works and what it requires from sequencing data.

### 2. System Specifications

I checked the computer's hardware using Linux commands such as `lscpu` and `lsblk` and recorded the specifications below:

- **CPU:** Intel Core i7-4770 @ 3.40 GHz
- **CPU configuration:** 4 physical cores / 8 threads
- **RAM:** 8 GB DDR3
- **Primary Storage:** TOSHIBA THNSNF12 119.2 GB SSD
- **Secondary Storage:** WDC WD10EZEX-60Z 931.5 GB HDD

These specifications provide the hardware baseline for later experiments measuring how an older computer handles bioinformatics workloads.

### 3. Technical Work and AI-Assisted Troubleshooting

Several problems occurred while preparing the research environment. I used AI to help interpret error messages and identify possible solutions, but I performed the commands and checked the results myself.

#### Remote Connection

I initially encountered an `Operation timed out` error while trying to connect to the server. By checking the server's internal IP address with `hostname -I`, I was able to identify the correct address and reconnect through SSH.

#### Package Manager Recovery

A software installation problem involving `med-config` caused Ubuntu's package manager to stop completing installations and produced the message:

`Sub-process /usr/bin/dpkg returned an error code 1`

With help from the AI assistant, I investigated the problem, cleaned up the affected dependencies, and used:

`sudo dpkg --configure -a`

to complete the interrupted package configuration.

This restored the package-management system and allowed me to continue preparing the research environment.

#### STRait Razor Testing

I also confirmed that the compiled STRait Razor program could run on the Linux system and load its configuration files, including 
`ForenSeqv1.27.config`.

This was an important step because it established that the main analysis software could run on the older computer before I began testing it with authentic sequencing data.

### 4. Research Session Log

The continuous research sessions and remote connections were recorded using Linux system logs.

![Linux System Session Log](./last_command_log.png)

*Figure 1: Linux session log showing the research and troubleshooting sessions.*

### 5. Problems Encountered During Testing

#### NCBI Data Access

I initially attempted to obtain sequencing data through automated terminal requests using tools such as `wget` and `curl`. These attempts produced repeated `403 Forbidden` and `404 Not Found` responses.

Because I could not reliably obtain the required data through this method, I decided to use another approach for acquiring the authentic dataset rather than spending the entire research session troubleshooting the network connection.

#### Testing With Synthetic Data

Before obtaining the authentic sequencing data, I tested STRait Razor using synthetic FASTQ-like inputs ranging from 1 read to 1,000,000 reads.

The tests consistently finished in less than 0.008 seconds and did not produce the expected extended CPU activity.

This suggested that the synthetic files did not sufficiently reproduce the structure of real sequencing data required by the program.

In particular, the test files did not contain the authentic sequencing headers and STR-related sequence structures expected by the analysis software.

This was an important result: simply increasing the number of reads was not enough to create a realistic performance test. I needed to use authentic sequencing data.

### 6. Plan for the Next Research Session

The next step was therefore to obtain the authentic NIST Forensic DNA Open Dataset and transfer the data to the Linux server.

The planned workflow was:

- Obtain the authentic FASTQ files through a working computer and web connection.
- Transfer the verified files to the research server using `scp`.
- Test the authentic data with STRait Razor.
- Measure runtime and computer resource use during processing.
- Use these measurements as the basis for later resource-constrained experiments.

### 7. Reflection

This session changed the way I thought about computational research.

At first, I assumed that getting the program to run would be the main challenge. Instead, I found that obtaining suitable scientific data and understanding the input requirements could be just as important.

AI was particularly useful for helping me interpret unfamiliar errors and compare possible explanations. However, I had to verify the suggestions experimentally.

This experience reinforced an important part of my research question: in resource-constrained scientific computing, the challenge is not only the hardware itself. The knowledge required to set up, troubleshoot, and use the software can also become a significant barrier.

---

# 📅 Daily Research Log: August 21, 2026

## 📊 Research Task: Memory Limits and Preliminary FastQC Performance Testing

### 1. Objective

After establishing the basic software environment, I began testing how the older computer handled a larger sequencing-related workload.

The goals of this session were to:

- Test the system under a controlled memory limit.
- Examine how processing time changed with FastQC's `-t` settings of 1, 4, and 8.
- Measure maximum RAM usage during the experiments.
- Create a simple visualization of the performance results.
- Begin developing a reproducible method for measuring computational resources.

### 2. Hardware and Resource Configuration

The computer used for the experiment was:

- **CPU:** Intel Core i7-4770 @ 3.40 GHz
- **CPU configuration:** 4 physical cores / 8 logical threads
- **RAM:** 8 GB DDR3
- **Primary Storage:** TOSHIBA THNSNF12 119.2 GB SSD
- **Secondary Storage:** WDC WD10EZEX-60Z 931.5 GB HDD

For this experiment, I configured the system with the `mem=8G` GRUB parameter and observed approximately **6.2 GiB of available memory** during the research environment setup.

The purpose was not to make the computer artificially powerful, but to create a controlled and repeatable environment for studying how an older computer behaves under limited resources.

### 3. Performance Experiment

I used a 1.1 GB high-throughput FASTQ dataset for the initial performance experiment.

I compared three thread settings:

- **`-t 1`:** baseline setting
- **`-t 4`:** four requested threads
- **`-t 8`:** eight requested threads

This was an initial FastQC benchmark to understand the behavior of the older computer, rather than a benchmark of a complete forensic DNA workflow.

The measured results were:

| FastQC `-t` setting | Processing Time | Maximum RAM Usage |
|---|---:|---:|
| 1 | 4.50 s | 196.8 MB |
| 4 | 2.17 s | 274.8 MB |
| 8 | 2.16 s | 297.8 MB |

The recorded processing time decreased from 4.50 seconds to 2.17 seconds when the FastQC thread setting increased from 1 to 4. Increasing the setting from 4 to 8 produced almost no further improvement, while maximum RAM usage increased.

#### Limitations of the Preliminary Benchmark

*Retrospective clarification (December 2026):*

This was a preliminary FastQC benchmark on one computer, not a complete STRait Razor analysis. FastQC's handling of the `-t` option depends on the software version and input workload; a requested thread setting does not by itself establish how many physical cores or logical CPU threads were used. These results alone therefore do not establish CPU thread-scaling performance.

I need to repeat the benchmarks, verify the FastQC version and input workload, and monitor CPU and disk activity before drawing broader conclusions. The STRait Razor pilot on the actual NIST PowerSeq 46GY FASTQ data and validation of the output against reference data remain future work, as documented in the [September 8 environment check](./03_STRaitRazor/00_Setup_and_Readiness/STRaitRazor_Environment_Check_2026-09-08.md).

### 4. Performance Visualization

![FastQC Performance at Different Thread Settings](./fastqc_performance.svg)

*Figure 1: Recorded FastQC processing time and maximum RAM usage under three requested thread settings. The display chart was replotted and its labels clarified in December 2026; the measured values are unchanged.*

The graph illustrates the trade-off between processing time and memory use.

The largest observed change occurred between the FastQC settings of 1 and 4, where processing time decreased from 4.50 seconds to 2.17 seconds.

The change from settings 4 to 8 was very small, decreasing processing time by only 0.01 seconds while increasing maximum RAM usage from 274.8 MB to 297.8 MB.

This graph describes the observed differences between the requested settings, not verified CPU utilization or the scaling of a full forensic workflow.

---

### 5. Research Session Log

The research and troubleshooting sessions for August 21 were recorded using the Linux system logs.

#### Research Session Times

- **Session Alpha:** 18:06 – 21:39 — 3 hours 33 minutes
- **Session Beta:** 18:24 – 19:30 — 1 hour 6 minutes
- **Session Gamma:** 21:14 – 21:39 — 25 minutes
- **Session Delta:** 21:47 – Present — memory-limited experiment
- **Session Epsilon:** 21:51 – Present — performance visualization work

The recorded sessions represented more than **4 hours 20 minutes** of research activity on August 21.

![Forensic Execution Log](./last_command_log_3.png)

*Figure 2: Linux session log showing the research and benchmarking sessions on August 21, 2026.*

---

### 6. Commands Used for System Measurements

The following commands were used to inspect the computer's hardware and available resources:

```bash
# Check CPU architecture, physical cores, and logical threads
lscpu

# Monitor CPU activity and memory usage
htop

# Check available and used memory
free -h
```

### 7. Controlled Memory Configuration

To create a controlled memory environment, I modified the GRUB configuration:

```bash
# Open the GRUB configuration
sudo nano /etc/default/grub

# The relevant configuration was:
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash mem=8G"

# Apply the updated configuration
sudo update-grub

# Restart the computer
sudo reboot
```

This allowed me to conduct the experiment under a defined memory configuration rather than relying only on the computer's default settings.

### 8. Process Recovery During Testing

During some experiments, a process became unresponsive and the terminal output became difficult to control.

I used:

```bash
# Stop the STRait Razor process if it becomes unresponsive
sudo pkill -9 str8rzr

# Reset the terminal display
reset
```

This allowed me to recover the research environment and continue testing.

### 9. Preliminary FastQC Benchmark

I used FastQC to perform a controlled comparison of different thread settings:

```bash
# 1-thread experiment
/usr/bin/time -v fastqc -t 1 forensic_heavy_target.fastq 2> benchmark_t1.txt

# 4-thread experiment
/usr/bin/time -v fastqc -t 4 forensic_heavy_target.fastq 2> benchmark_t4.txt

# 8-thread experiment
/usr/bin/time -v fastqc -t 8 forensic_heavy_target.fastq 2> benchmark_t8.txt
```

The `-t` option specifies FastQC's requested thread setting; its actual parallel processing behavior depends on version and workload. `/usr/bin/time -v` records elapsed time and maximum resident memory usage.

### 10. Creating the Performance Graph

I used Python and Matplotlib to turn the measured results into a graph. The following code recreates the PNG version of the benchmark graph, with chart title and axis labels clarified in December 2026. The original measured values have not been changed:

```bash
cat << 'EOF' > STRaitRazor/draw_chart.py
import matplotlib.pyplot as plt
import numpy as np

threads = [
    '-t 1',
    '-t 4',
    '-t 8'
]

elapsed_times = [4.50, 2.17, 2.16]
ram_usage = [196.8, 274.8, 297.8]

fig, ax1 = plt.subplots(figsize=(9, 6), dpi=300)

ax1.grid(True, linestyle='--', alpha=0.6)

bars = ax1.bar(
    threads,
    elapsed_times,
    width=0.4,
    label='Elapsed Time (s)',
    alpha=0.85,
    edgecolor='black',
    linewidth=1
)

ax1.set_xlabel('FastQC thread setting', fontsize=12)
ax1.set_ylabel('Execution Time (Seconds)', fontsize=13, fontweight='bold')
ax1.set_ylim(0, 5.5)

ax2 = ax1.twinx()

ax2.plot(
    threads,
    ram_usage,
    marker='o',
    markersize=10,
    linewidth=2.5,
    label='Max RAM Usage (MB)'
)

ax2.set_ylabel('Maximum RAM Usage (MB)', fontsize=13, fontweight='bold')
ax2.set_ylim(0, 350)

for bar in bars:
    height = bar.get_height()
    ax1.annotate(
        f'{height:.2f}s',
        xy=(bar.get_x() + bar.get_width() / 2, height),
        xytext=(0, 5),
        textcoords="offset points",
        ha='center',
        va='bottom',
        fontsize=11,
        fontweight='bold'
    )

for i, txt in enumerate(ram_usage):
    ax2.annotate(
        f'{txt:.1f} MB',
        (threads[i], ram_usage[i]),
        textcoords="offset points",
        xytext=(0, 10),
        ha='center',
        fontsize=11,
        fontweight='bold'
    )

plt.title(
    'Preliminary FastQC Benchmark: Runtime and Memory Usage',
    fontsize=14,
    fontweight='bold',
    pad=20
)

fig.tight_layout()

plt.savefig(
    'STRaitRazor/forensic_benchmark_chart.png',
    dpi=300
)

print("Graph has been successfully generated as 'forensic_benchmark_chart.png'!")
EOF

python3 STRaitRazor/draw_chart.py
```

### 11. Moving Results to the MacBook

I transferred the generated graph from the Linux server to my MacBook so I could review and use it as part of the research documentation:

```bash
scp USER@SERVER_IP:~/STRaitRazor/forensic_benchmark_chart.png ~/Desktop/

open ~/Desktop/forensic_benchmark_chart.png
```

---

# 📚 Overall Reflection

These early research sessions taught me that scientific computing involves much more than running an analysis program.

Before I could begin the main forensic DNA analysis, I had to:

- build a working Linux environment,
- install and manage scientific software,
- establish a reliable connection to the research computer,
- troubleshoot software and network problems,
- understand the input requirements of STR analysis software,
- obtain appropriate sequencing data,
- and develop a way to measure computational performance.

AI played an important supporting role throughout this process. I used it to explain unfamiliar commands, interpret error messages, suggest possible causes, and help me compare different troubleshooting approaches.

However, I did not treat AI's answers as automatically correct. I tested the suggested commands, examined the results, and made the final decisions myself.

This experience helped shape the larger research question behind this project:

> **Can scientific bioinformatics workflows remain practical and accessible when researchers have limited computing resources and limited prior technical experience?**

The early results suggest that hardware is only part of the challenge. Learning how to install software, understand errors, obtain data, and operate unfamiliar tools can create an equally important barrier.

This is why I am interested in studying AI-assisted scientific computing as part of the research workflow itself. Rather than viewing AI simply as a way to generate code, I am exploring whether it can help reduce the technical barriers that prevent researchers from using scientific computing tools in the first place.

---

# 🙏 Acknowledgments

I am grateful to the researchers and developers who created the scientific methods, open-source software, and computing tools used in this project.

In particular, I appreciate the work behind STRait Razor, Ubuntu, Miniconda, Bioconda, FastQC, Python, and the many open-source projects that make computational research possible outside of large research institutions.

I also appreciate the role of AI-assisted tools in helping me learn unfamiliar technical concepts. The most valuable part of using AI was not receiving an immediate answer, but learning how to ask better questions, test proposed solutions, recognize mistakes, and understand why a solution worked.

My goal with this project is to document that learning process honestly while exploring how computational biology can be carried out with limited resources.
