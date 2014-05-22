# Modeling Target: Release Speed Monitoring (13.10.x)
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

# Modeling Target: Decision on Type of Monitoring
## Static Input (from trackside) in Test Environment:
1. Movement Authority, including **release speed **(not calculated on board)
 - Link to Subset-026-7
 - List of supervised targets
 - V_FLOI_DMI Subset-026-3.13.10.4.4
 - Chapter 3 Table 8
2. Table with distances and type of monitoring (as boolean)

## Dynamic Input

## Dynamic Output
1. Decision for Pre Indication Monitoring

## Link the model to the computations coming from SystemC from URO

# Modeling Target: Decision on MRSP
More related to Trackdescription







# Compare to generated test cases from ERA tool
http://www.era.europa.eu/Core-Activities/ERTMS/Pages/Braking-Curves-Simulation-Tool.aspx
