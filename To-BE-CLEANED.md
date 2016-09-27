# Decider #

This is our strategic decision support service(SDSS). 

We are developing it in the Density Functional Theory (DFT) domain.

We are using DFT because we have accesses to a reasonable amount of data.see  [Jacob](https://github.org/wallergroup/jacob).

The app is currently based on [Grails](https://grails.org/) for the font end, and a thin wrapper over [Gambit](https://github.com/gambitproject/gambit).

The app presents a pipeline, starting with an input form a user in the form of a 3D sketcher, and some sliders for parameters.


The domain models in this system are the:

-MolecularSystem is used for database queries and it contains fields: name, smiles, and tanimoto which is the similarity based on the smiles of the query and reference points.

-Strategy contains fields: system(smiles?), functional and functioanlCategory (e.g. B3LYP 4th-rung), basisset and basissetCategory(e.g. 3-21G double zeta), percentage error (value-referenceValue/referenceValue *100/1), tanimoto the similarity based on the smiles of the query and reference points, complexity which is calculated by the complexityCalcualtorService.

-Matrix interface and a NDimensionalMatrix is an implementation. (Matrix is a generic groovy Map based container)

-PayoffMatrix interface and a NDimensionalPayoffMatrix which is an implementation which also extends the NDimensionalMatrix. (PayoffMatrix adds an additional list to Matrix  in order to store the playerStrategies).

-OutputMethod functional, basiset, weight which is the payoff?, and normalizedWeight (?), and numAppearances is the number of datapoints used to support this decision.


The services that process the request are as follows:

-The StrategyFinderService is a composite of services.
   It does the following:
    - mathchingSystems = msf.findMatchingSystems(smiles,tanimotoCutoff) This generated the matching system, and uses the injected matchingSystemFinder bean (msf).
    - queryForSystems(matchingSystems) This generates a list of strategies, which comes from Jacob.
    - complexityCalculator computed the payoffs for each of the strategies
      -numberOfAtoms in smiles query, basisset complexity is alpha*zeta+beta*polarization+gamma*diffuse, and functional complexity is the rung of Jaocb's ladder.
    and then it is =1-(basissetComplexity _ functioanlComplexity)/systemComplexity
   - gameTheoryGamePopulator is used to .constructGame(strategies) resulting in gamePayoffs.
   - gemeTheoryManager.findNAshEquilibria(gamePayoffs, smiles) is used to solved




The knowledge base is obtained from JACOB, this is achieved by RESTful calls.

