# Bancada de testes

Mede quanto os testes levam e quantos jobs a organização roda ao mesmo tempo. Só tem o workflow: o código testado é um commit
fixo, baixado na hora. Não publica nada e não usa segredo.

    gh workflow run bancada.yml -R overtraining-app/bancada-de-testes -f rodada=R1 -f partes=32 -f workers=2 -f grupos=0
