# Action-Conditioned CVAE Architecture

## Objective

Develop a Conditional Variational Autoencoder (CVAE) that generates plausible next environment observations based on the current observation and agent action.

## Motivation

The deterministic CNN baseline achieved 95.08% validation object prediction accuracy, outperforming the persistence baseline of 72.42%. However, visual evaluation revealed limitations in turning actions and predictions involving partially observable regions.

A CVAE will be explored to model uncertainty and generate multiple plausible future observations.

## Proposed Architecture

- **Input:** Current observation (20 × 7 × 7) and one-hot encoded action (3).
- **Encoder:** Extract features from current and next observations along with action information during training.
- **Latent Space:** Learn a probabilistic representation using mean and log-variance, initially with 32 latent dimensions.
- **Reparameterization:** Sample latent vectors while enabling gradient-based optimization.
- **Decoder:** Generate next-observation predictions conditioned on the current observation, action and sampled latent vector.
- **Output Heads:** Separate categorical predictions for object, colour and state.

## Training Strategy

- Categorical cross-entropy reconstruction loss.
- KL divergence regularization.
- Adam optimizer.
- Initial training for 20 epochs.
- Episode-level training and validation splits.

## Evaluation Strategy

- Compare prediction accuracy against the CNN baseline.
- Evaluate action-wise performance.
- Visualize actual and generated observations.
- Assess diversity and consistency of generated predictions.
- Evaluate multi-step generation stability.

## Expected Outcome

An action-conditioned generative world model capable of producing plausible future observations while representing uncertainty in partially observable environments.

The proposed architecture and hyperparameters will be validated experimentally during implementation.
