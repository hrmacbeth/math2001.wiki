1. Let $x$ be a rational number whose square is 4, and which is greater than 1. Show that $x=2$.

   Suggested steps: Prove that $x(x+2)=2(x+2)$, then cancel to deduce that $x=2$.
    
2. Let $s$ be a rational number for which $3s \leq -6$ and $2s \geq -4$. Show that $s=-2$.

   You will probably use the lemma `le_antisymm`, stating if $x\leq y$ and $x\geq y$ then $x = y$.
    
3. Let $a$ and $b$ be real numbers for which $a = 2 - b$. Show that either $a + b = 2$ or $a + b = 8$.
    
4. Let $t$ be a rational number and suppose that $t=-2$ or $t=3$. Show that $t^2-t-6=0$.
 
5. Let $x$ be any integer. Show that $2x \neq 7$.

   You will probably use the lemma `le_or_succ_le`, stating that for integers $x$, $y$ either $x\leq y$ or $x \geq y+1$.
    
6. Let $t$ be a real number for which $t^3=t^2$. Show that either $t=1$ or $t=0$. 

   You will probably use the lemma `eq_zero_or_eq_zero_of_mul_eq_zero` (stating that if $ab=0$ then either $a=0$ or $b=0$), as well as the `cancel` tactic.
