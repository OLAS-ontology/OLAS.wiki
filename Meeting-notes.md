Jan 27, 2025

Attendees: Jie, Leo, Oliver

Discussed the lab model design pattern, proposed some relations of lab models with related critical associated entities.

- model for: domain - lab model, range - entity, specify animal can be used for what studies in lab 
  - model for pathogen: domain - lab model, range - pathogen, specify what pathogen can be studied by the model
  - model for disease: domain - lab model, range - disease, specify what disease can be studied by the model
     <p>JZ comments: may make it more general, such as 'model for disease or phenotype', then we can use same relation for 'sepsis' kind of phenotype study.
- model animal: domain - lab model, range - organism, indicate organism used in a model in lab
     <p>JZ comments: 
     - may not correct, it should be is_a relation.
     - may consider another relation like, 'simulate condition in organism', to indicate like mouse animal model for human disease
- model objective: domain - lab model, range - objective specification, indicate the objective for using the lab model, such as vaccine safety objective, vaccine efficacy objective, etc.


