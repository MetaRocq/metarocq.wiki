*Date:* Sunday, January 14th

*Time:* 09:00 - 12:30

In this tutorial, we will present the MetaCoq library of Coq and the features
for certified meta-programming it provides. MetaCoq allows users to write
meta-programs on Coq terms and to specify and verify those programs w.r.t. the
metatheory of Coq, which is formalized in MetaCoq. MetaCoq includes in
particular a verified type-checker for a large fragment of Coq and a verified
erasure procedure from Coq to untyped lambda-calculus. The objective of this
tutorial is to give an overview of the library. It focuses on MetaCoq's features
for the development of plugins and tactics inside Coq. The tutorial will consist
of four parts:

- An introduction to the goals of the project
- A tour of the formalized metatheory of Coq: the typing judgement 
  and its main properties, the challenges of writing a sound and complete 
  type-checker for it, and the verified extraction procedure to OCaml.

- An introduction to the Template Monad for the development of meta-programs
  manipulating the AST of Coq terms and for interacting with the environment and
  the Coq kernel. We will present a simple example of a transformation in an
  interactive plugin development session.
  
- A hands-on exercise session, aimed at writing simple meta-programs.
## Attendance

Attendance either physically with a POPL registration, or remotely via Zoom.
Please send an [email](mailto:yannick.forster@inria.fr) before Friday, January 12th to get access to the Zoom room.

## MetaCoq installation instructions

We require all users to install the `coq-metacoq-template` package via `opam`. Version `1.2.1+8.17` or `1.2.1+8.18` are preferred.

If you do not have Coq installed yet, we recommend using the [Coq platform](https://coq.inria.fr/download) to install.

If you do not already have an editor for Coq installed, we recommend using [VSCode](https://code.visualstudio.com/) with the [VSCoq legacy plugin](https://marketplace.visualstudio.com/items?itemName=coq-community.vscoq1).

If you have trouble installing, please ask questions on MetaCoq's [zulip channel](https://coq.zulipchat.com/#narrow/stream/237658-MetaCoq/).

## Schedule

- 09:00 - 09:10 Installation and debugging
- 09:10 - 09:30 Introduction to the project
- 09:30 - 10:15 The MetaCoq formalizations
- 10:15 - 10:30 The TemplateCoq monad
- 10:30 - 11:00 *Break*
- 11:00 - 11:30 Live programming in MetaCoq
- 11:30 - 12:30 Exercise session

## Attendees

If you know in advance that you are attending the tutorial, we kindly ask you to edit this page and fill in your name and attendance mode here:

- Tomas Diaz, in person
- Mara Malewski, in person
- Son Ho, in person
- Dominique Larchey-Wendling, online
- Mukesh Tiwari, online
- Neea Rusch, online
- Ian Shillito, online
- Julin Shaji, online
- Arpan Agrawal, online
- Sorin Stratulat, online
- Yakir Forman, online
- Tephilla Prince, online
- Puneet Gill, online
- Milad Ketabi, online
- Julio Di Egidio, online
- Jan Menz, in person
- Mario Carneiro, online
- Tadeusz Litak, online