- KL div, model term rewriting . Minimizing surprise
-Certainly! CD-categories, or cartesian differential categories, are a framework for modeling differentiation in a categorical setting. They allow us to abstract the notion of derivative and perform computations similar to those in differential calculus, but in a more general context.

To compute with CD-categories, we first need to understand the basic structure and properties of a CD-category. A CD-category is a category C equipped with three additional pieces of data:

1. For each object A in C, a morphism A → A × A called the diagonal and denoted by ΔA.
2. For each pair of objects A and B in C, a morphism A × B → B × A called the symmetry and denoted by σA,B.
3. For each morphism f: A → B in C, a morphism D[f]: A × A → B called the derivative of f.

These structures must satisfy certain axioms that generalize the properties of derivatives in calculus, such as linearity, product rule, and chain rule.

Now, let's see how we can perform computations in a CD-category:

1. Computing derivatives: Given a morphism f: A → B, we can compute its derivative D[f]: A × A → B. This is done by applying the derivative operation D to f. The derivative D[f] takes a pair of inputs (a, a') from A × A and gives an output in B that represents the "rate of change" of f at a in the direction a'.

2. Chain rule: If we have morphisms f: A → B and g: B → C, we can compute the derivative of their composite g ∘ f using the chain rule: D[g ∘ f] = D[g] ∘ (f × f) ∘ ΔA.

3. Product rule: If we have morphisms f: A → B and g: A → C, we can compute the derivative of their product (f, g): A → B × C using the product rule: D[(f, g)] = (D[f] ∘ (idA × π1), D[g] ∘ (idA × π2)) ∘ (ΔA × σA,A), where π1 and π2 are the projections from A × A to A.

4. Linear morphisms: A morphism f: A → B is called linear if its derivative D[f] factors through the projection π1: A × A → A, i.e., if there exists a morphism f': A → B such that D[f] = f' ∘ π1. Linear morphisms behave like linear maps in calculus.

5. Higher-order derivatives: We can also compute higher-order derivatives by repeatedly applying the derivative operation. The nth derivative of f: A → B is denoted by Dn[f]: A × An → B, where An is the n-fold product of A with itself.

These are just a few examples of the kinds of computations that can be performed in a CD-category. The power of this framework is that it allows us to reason about differentiation in a wide variety of settings, including not just traditional calculus but also algebraic geometry, computer science, and physics.

To perform actual computations, we would need to work in a specific CD-category, such as the category of smooth functions between Euclidean spaces (which gives us classical calculus) or the category of polynomial functions between vector spaces over a field (which gives us algebraic geometry). The specific rules and techniques for computation will depend on the choice of CD-category.

CD-categories provide a general, abstract framework for reasoning about differentiation, and they allow us to transfer intuitions and techniques from classical calculus to a wide range of mathematical contexts.