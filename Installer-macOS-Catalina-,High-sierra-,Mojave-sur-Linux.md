Welcome to the create_macosx_vm_in_kvm wiki!

Publié par Olivier Fransois: 07-07-2020

![logo]()
																	
# Un petit tutoriel sur la configuration d’une simple VM macOS dans QEMU, accélérée par KVM.

## QU’EST-CE QUE KVM ?

La machine virtuelle basée sur le noyau (KVM) est un module de virtualisation du noyau Linux qui permet au noyau de fonctionner comme hyperviseur.

KVM convertit Linux en hyperviseur de type 1 (métal nu) et nécessite un processeur avec des extensions de virtualisation matérielle, comme Intel VT ou AMD-V.

## DEPENDENCES

Qemu 3.1 ou version ultérieure.
Python3.

pip. Modules KVM activés.

Un ordinateur Mac n’est PAS requis
