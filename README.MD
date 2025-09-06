## Configurando o ambiente Qiskit.

Primeiro instalar o Qiskit SDK e o Qiskit Runtime.

O python e um pre requisito.

Este tutorial foi feito no linux

crie um ambiente virtual com o seguinte comando:
python3 -m venv .venv
agora ative o ambiente:
source .venv/bin/activate

instale o Qiskit sdk com o comando:
pip install qiskit
instale o Runtime com o comando:
pip install qiskit-ibm-runtime

se voce quiser rodar o qiskit com jupyter instale o pacote extra:
pip install qiskit[visualization]
agora instale o jupyter:
pip install jupyter
para abrir basta digitar o comando:
jupyter notebook <path/to/notebook.ipynb>
