

# Modelling Release Speed Monitoring
## Static Input Data (from trackside) in Test Environment:

1. Movement Authority, including **release speed **(not calculated on board)
 - Link to Subset-026-7
2. Static Speed Profile
3. Gardient Profile (equals 0)
4. Lenth of Track
5. Starting position of track x=0

## Dynamic Input Data (calculated on-board) in System under Test:

### Used in modelling 
1. **Estimated speed**(from odometry)

### Used during test case generation

## Dynamic Output Data (calculated on-board):
1. DMI - warning

## Output
1. State Chart model 

# Modelling Decision on Type of Monitoring
## Static Input
1. 
2. Table with distances and type of monitoring (as boolean)
## Dynamic Input

## Dynamic Output
1. Decision for Pre Indication Monitoring

## Link the model to the computations coming from SystemC from URO