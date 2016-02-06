# Version 2 api changes
## Goal
The goal is to start a game like this:


    -- Load the ESGE initializer module
    import qualified Esge.Run as ERun

    -- Load a custom addon module
    import qualified MyAddon1 as A1

    -- Load a second addon module
    import qualified MyAddon2 as A2

    main :: IO ()
    main = do
        -- Initialize everything, load story file, run plausability chacks
        ERun.runRepl "storyFile.esge" $
            -- Provide the esge defaults
            ERun.initRepl $
            -- Add the custom modules
            A1.initRepl $
            A2.initRepl $

## Module design
A module should provide at least an initRepl function which registers at the terminal und ingame.  It should have an encapsulated init which does only the ingame modifications.  Later there will be additional forms of game play, not just repl.

    module MyAddon1 (init, initRepl) with
    import qualified Esge.Terminal as ET
    import qualified Esge.Cort as EC
    import qualified Esge.Run as ERun
    import Text.Parsec (Parsec)

    initRepl :: ERun.ActionFactory ->  IO ERun.ReplLoader
    initRepl fac = ERun.replLoader (termModifier fac, init fac 
                                                             $ ET.ingame term)

    init :: ER.ActionFactory -> EC.Ingame -> ERun.IngameLoader
    init fac ingame = ERun.ingameLoader (plausabilityChecks,
                                         parserAddons,
                                         ingameModifier fac)

    replCommands :: ER.ActionFactory -> [ET.Terminal -> ET.Terminal]
    ...

    plausabilityChecks :: [EC.Ingame -> Bool]
    ...

    parserAddons :: [Parsec String () EC.Storage]
    ...

    ingameModifier :: ERun.ActionFactory -> [EC.Ingame -> EC.Ingame]
    ...

## API changes
The only change is inside the parser module because the custom parser addons have to be passed.

Additional type is:

    type BlockParser = Parsec String () EC.Storage

    loadFile :: FilePath -> IO (Either ParseError [Storage])
will become

    loadFile :: [BlockParser] -> FilePath -> IO (Either ParseError [Storage])
and

    loadString :: SourceName -> String -> Either ParseError [Storage]
will become

    loadString :: [BlockParser] -> SourceName -> String -> Either ParseError [Storage]



## New Storage types
### Item
Something which lies around in rooms and can be picked up.  Nothing more will be possible yet since trigger are not yet part of v0.2.

Its properties are
* Name
* Description
* Weight - Individual must be strong enough to pick it up
* Space - Individual must have enough space to store it somewhere