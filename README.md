<p align="center">
  <a href="https://saikirankumarnalla.github.io"><img src="https://www.gitskins.com/api/section/hero?username=saikirankumarnalla&amp;theme=github-dark&amp;avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F64895527%3Fv%3D4" alt="Sai Kiran Kumar Nalla, GitSkins hero visual" /></a>
</p>

<h2 align="center">Sai Kiran Kumar Nalla, PhD</h2>

<p align="center">
  <strong>Medical Imaging · Physics-AI · Scientific Simulation</strong><br />
  <sub>PhD in Medical Imaging &amp; Radiophysics (Université de Toulouse, 2026) · École polytechnique · Toulouse, France · Open to R&amp;D, imaging &amp; AI roles</sub>
</p>

<p align="center">
  <a href="https://saikirankumarnalla.github.io"><img src="https://img.shields.io/badge/Portfolio-saikirankumarnalla.github.io-0F172A?style=for-the-badge&amp;logo=safari&amp;logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/sai-kiran-kumar-nalla-3a325314a/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" /></a>
  <a href="https://scholar.google.com/citations?user=vwCkGDgAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-Publications-4285F4?style=for-the-badge&amp;logo=googlescholar&amp;logoColor=white" alt="Google Scholar" /></a>
  <a href="mailto:saikirankumarnalla@gmail.com"><img src="https://img.shields.io/badge/Email-saikirankumarnalla%40gmail.com-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PET%20Validation-2%20Hospitals%20%C2%B7%20576%20Comparisons-0284C7?style=flat-square" alt="PET Validation" />
  <img src="https://img.shields.io/badge/Microfluidic%20CFD-1%2C139%20Converged%20Runs-0D9488?style=flat-square" alt="Microfluidic CFD" />
  <img src="https://img.shields.io/badge/AUV%20Benchmark-3%2C021%20Hulls%20%C2%B7%201.59%25%20MAPE-2563EB?style=flat-square" alt="AUV Benchmark" />
  <img src="https://img.shields.io/badge/Tenglish%20NLP-17%20Tokenizers%20%C2%B7%20Lossless%20Phonokey-D97706?style=flat-square" alt="Tenglish NLP" />
</p>

---

## About

I build physics-based simulators with known ground truth spanning **3D clinical PET/CT reconstruction**,
**multiphase microfluidic CFD**, and **underwater-vehicle aerodynamics &amp; 6-DOF dynamics**. Alongside them,
I develop physics-informed ML surrogates and domain-specific tokenization benchmarks.

---

## Featured Projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3 align="center"><a href="https://github.com/SaiKiranKumarNalla/TheraTrace">TheraTrace</a>: AI Eligibility for PSMA Radioligand Therapy</h3>
      <p align="center">
        <a href="https://github.com/SaiKiranKumarNalla/TheraTrace">
          <img src="https://raw.githubusercontent.com/SaiKiranKumarNalla/TheraTrace/main/docs/figures/graphical_abstract.png" alt="TheraTrace graphical abstract" width="100%" />
        </a>
      </p>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch" />
        <img src="https://img.shields.io/badge/PSMA%20%7C%20FDG-PET%2FCT-0284C7?style=flat-square" alt="PSMA FDG PET/CT" />
        <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="MIT" />
      </p>
      <p>
        Decision-level audit of an automated PSMA/FDG PET/CT pipeline for [¹⁷⁷Lu]Lu-PSMA therapy on 100 DEEP-PSMA patients.
        AI outlines matched experts closely (median Dice <strong>0.96 / 0.94</strong>), yet <strong>34/100</strong> patients
        received at least one changed eligibility decision, and a vision–language model reviewer (MedGemma) did not detect them better than chance.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/SaiKiranKumarNalla/cassoulet-sim">cassoulet-sim</a>: 3D PET Scanner Simulator</h3>
      <p align="center">
        <a href="https://github.com/SaiKiranKumarNalla/cassoulet-sim">
          <img src="https://raw.githubusercontent.com/SaiKiranKumarNalla/cassoulet-sim/main/docs/source/_static/evidence/sim_chain.png" alt="CASSOULET 3D PET simulation chain vs clinical measurement" width="100%" />
        </a>
      </p>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/CUDA%20%7C%20PyTorch-76B900?style=flat-square&amp;logo=nvidia&amp;logoColor=white" alt="CUDA PyTorch" />
        <img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square" alt="Apache 2.0" />
      </p>
      <p>
        Open-source physics-based 3D PET simulator with known ground truth (GE Discovery MI, Omni Legend, Quadra),
        BSREM/OSEM reconstruction, and CT-derived lesion tools. Validated against physical phantoms at two hospitals
        (<strong>−2.2 to −2.9%</strong> recovery bias across 576 comparisons).
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/SaiKiranKumarNalla/hemoflow-bench">hemoflow-bench</a>: Microfluidic RBC Flow</h3>
      <p align="center">
        <a href="https://saikirankumarnalla.github.io/hemoflow-bench/">
          <img src="https://raw.githubusercontent.com/SaiKiranKumarNalla/hemoflow-bench/main/docs/animations/anim01_particles_G4.gif" alt="hemoflow 2D shear-stress particle advection in a symmetric bifurcation" width="100%" />
        </a>
      </p>
      <p align="center">
        <img src="https://img.shields.io/badge/OpenFOAM-v2306-00599C?style=flat-square" alt="OpenFOAM" />
        <img src="https://img.shields.io/badge/FEniCSx-dolfinx-0F766E?style=flat-square" alt="FEniCSx" />
        <a href="https://saikirankumarnalla.github.io/hemoflow-bench/"><img src="https://img.shields.io/badge/Live%20Explorer-GitHub%20Pages-0EA5E9?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Live Explorer" /></a>
      </p>
      <p>
        Nondimensional 2D multi-fidelity CFD library (Newtonian, Bird–Carreau, Wu two-phase Euler–Euler) spanning
        13 microfluidic channel families and <strong>1,139 converged runs</strong>, paired with an
        <a href="https://saikirankumarnalla.github.io/hemoflow-bench/">interactive corpus explorer</a>.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/SaiKiranKumarNalla/auv-hull-surrogate">auv-hull-surrogate</a>: AUV CFD &amp; Physics-AI</h3>
      <p align="center">
        <a href="https://github.com/SaiKiranKumarNalla/auv-hull-surrogate">
          <img src="https://raw.githubusercontent.com/SaiKiranKumarNalla/auv-hull-surrogate/main/results/pilot/flow_front_Re3e6.gif" alt="OpenFOAM RANS flow past an AUV hull at Re 3e6" width="100%" />
        </a>
      </p>
      <p align="center">
        <img src="https://img.shields.io/badge/OpenFOAM-RANS-00599C?style=flat-square" alt="OpenFOAM RANS" />
        <img src="https://img.shields.io/badge/6--DOF-REMUS%20100-1D4ED8?style=flat-square" alt="6-DOF REMUS 100" />
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch" />
      </p>
      <p>
        Automated OpenFOAM hull pipeline (<strong>1.1%</strong> mean drag parity vs. Vardhan et al. 2023),
        Fossen 6-DOF vehicle validation, and physics-hybrid surrogate benchmark cutting test drag error to
        <strong>1.59% MAPE</strong> with halved monotonicity violations.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/SaiKiranKumarNalla/tenglish-lm">tenglish-lm</a>: Romanized Telugu NLP</h3>
      <p align="center">
        <a href="https://github.com/SaiKiranKumarNalla/tenglish-lm">
          <img src="https://raw.githubusercontent.com/SaiKiranKumarNalla/tenglish-lm/main/docs/plots/tokbench_open_v1_tradeoff.png" alt="Tokenization cost vs spelling robustness trade-off on romanized Telugu" width="100%" />
        </a>
      </p>
      <p align="center">
        <img src="https://img.shields.io/badge/NLP-Tokenization-D97706?style=flat-square" alt="NLP Tokenization" />
        <img src="https://img.shields.io/badge/Phonokey-Lossless%20BPE-B45309?style=flat-square" alt="Phonokey" />
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch" />
      </p>
      <p>
        Open-data benchmark of 17 tokenizers on romanized Telugu, continued-BPE vocabulary extension
        (<code>tekken</code> 3.35 → <strong>2.51 tok/word</strong>), lossless spelling-robust <code>phonokey</code>
        tokenization, and 25M-GPT BPC evaluation.
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://www.gitskins.com/api/section/projects?username=saikirankumarnalla&amp;theme=github-dark&amp;avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F64895527%3Fv%3D4" alt="saikirankumarnalla projects visual" />
</p>

---

## Technical Stack

- **Physics &amp; Simulation:**
  ![OpenFOAM](https://img.shields.io/badge/OpenFOAM-00599C?style=flat-square)
  ![FEniCSx](https://img.shields.io/badge/FEniCSx-0F766E?style=flat-square)
  ![PET/CT &amp; BSREM/OSEM](https://img.shields.io/badge/PET%2FCT%20%C2%B7%20BSREM%2FOSEM-1E40AF?style=flat-square)
  ![CFD &amp; 6-DOF Dynamics](https://img.shields.io/badge/CFD%20%C2%B7%206--DOF%20Dynamics-0284C7?style=flat-square)
  ![DICOM &amp; NIfTI](https://img.shields.io/badge/DICOM%20%C2%B7%20NIfTI-334155?style=flat-square)
  ![CAD &amp; 3D Printing](https://img.shields.io/badge/CAD%20%C2%B7%203D%20Printing-475569?style=flat-square)

- **ML &amp; Scientific Computing:**
  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white)
  ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white)
  ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&amp;logo=numpy&amp;logoColor=white)
  ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&amp;logo=scipy&amp;logoColor=white)
  ![CUDA &amp; CuPy](https://img.shields.io/badge/CUDA%20%C2%B7%20CuPy-76B900?style=flat-square&amp;logo=nvidia&amp;logoColor=white)
  ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&amp;logo=scikitlearn&amp;logoColor=white)

- **Engineering &amp; Web:**
  ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white)
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&amp;logo=react&amp;logoColor=61DAFB)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white)
  ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&amp;logo=git&amp;logoColor=white)
  ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&amp;logo=linux&amp;logoColor=black)

---

## Contact

<p align="center">
  <img src="https://www.gitskins.com/api/section/social?username=saikirankumarnalla&amp;theme=github-dark&amp;avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F64895527%3Fv%3D4" alt="saikirankumarnalla social visual" />
</p>

<p align="center">
  <a href="https://github.com/saikirankumarnalla">GitHub</a> ·
  <a href="https://saikirankumarnalla.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/sai-kiran-kumar-nalla-3a325314a/">LinkedIn</a> ·
  <a href="https://scholar.google.com/citations?user=vwCkGDgAAAAJ">Google Scholar</a> ·
  <a href="mailto:saikirankumarnalla@gmail.com">saikirankumarnalla@gmail.com</a>
</p>

<p align="center"><sub>Visual header powered by <a href="https://www.gitskins.com/github-profile-readme-generator?utm_source=github_readme&amp;utm_medium=readme&amp;utm_campaign=footer&amp;utm_content=saikirankumarnalla">GitSkins</a></sub></p>
