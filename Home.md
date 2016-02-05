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
        ERun.runEsge "storyFile.esge" $
            -- Provide the esge defaults
            ERun.init $
            -- Add the custom modules
            A1.init $
            A2.init $
