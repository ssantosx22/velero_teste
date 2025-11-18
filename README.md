# velero_teste
Testando o funcionamento do veleiro, para backups/snapshots.

O que é Velero?
Velero é um projeto open source desenvolvido pela Heptio, antes chamado de Ark, para backup, restore e migrações de recursos e volumes do Kubernetes facilmente.

Velero consiste de:

Um servidor rodando em seu cluster
Uma CLI para rodar comandos no servidor Velero
O que ele faz?
Armazena recursos do Kubernetes em Object Storages altamente disponíves(S3, GCS, Blob Storage, etc)
Faz backup de PVs/PVCs usando mecanismos de snapshot de discos dos provedores cloud
Agendamento de backups com a sintaxe cron
Rotacionamento de backups automático com TTL(Time to Live)
Tem suporte a plugins desenvolvidos pela comunidade
