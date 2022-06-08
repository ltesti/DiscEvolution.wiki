# Numerical implementation of MHD advection

## Giovanni's comments on commit 93666ae

- The safety factor of 0.1 in the timestep looks quite conservative. Formally advection should be stable until 0.5 so we can probably increase it to 0.2-0.3 which would be a big difference in runtime, but it needs to be tested obviously. Considering how quick these simulations are, I think it is fine to leave it like this, but let's keep it in mind if at a certain point we need to make these simulations faster.

- The scheme seems 1st order (donor cell) to me - I don't see a higher order interpolation. Am I correct? I gave a look at the dust and it looks exactly the same thing, so we are being consistent. With smooth solutions like the analytical ones it's probably fine. However I'm slightly worried that if there is a very sharp surface density gradient a donor cell scheme will be very diffusive - especially important if one goes to the regime of very low or vanishing viscosity. As before, maybe we can keep it as it is for now but keep it in mind for the future.

