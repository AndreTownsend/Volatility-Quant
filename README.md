# VOLATILITY (QUANT)

 # ◦ Pipeline:
 Quotes to implied vols, then per-expiry SVI fits, butterfly and calendar arbitrage checks, and a Dupire local-vol surface.
   
  #  ◦ Validation: 
  The fitted surface lands within 0.09 vol points of the known true surface on average (worst case 0.73), and a local-vol Monte Carlo reprices 1-year calls to within about 0.03.
