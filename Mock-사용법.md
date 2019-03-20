길게 

mockgen -source=p2p/handshake.go -mock_names=HSHandlerFactory -destination=p2p/mocks/mock_hshandlerfactory.go

짧게 

mockgen github.com/aergoio/aergo/types AergoRPCServiceClient > mock_types.go