## Configurando o ambiente Qiskit.

### ESTE TUTORIAL E APENAS O TUTORIAL DA IBM!

O python e um pre requisito.
Este tutorial foi feito no linux

1. Primeiro instalar o Qiskit SDK e o Qiskit Runtime.

   - crie um ambiente virtual com o seguinte comando:
     `python3 -m venv .venv`
   - agora ative o ambiente:
     `source .venv/bin/activate`
   - Instale o Qiskit sdk com o comando:
     `pip install qiskit`
   - instale o Runtime com o comando:
     `pip install qiskit-ibm-runtime`

2. Se voce quiser rodar o qiskit com jupyter instale o pacote extra:
   `pip install qiskit[visualization]`

   - agora instale o jupyter:
     `pip install jupyter`
   - para abrir basta digitar o comando:
     `jupyter notebook <path/to/notebook.ipynb>`
