# MMRC Architecture

@startuml MMRC Core

package "Components" as PC {
    component "Lights" as L
    component "Signals" as S
    component "Turnouts" as TO
    component "Locos" as LO
    component "Carriages" as C
} 

component "Event Bus" as EB

component "State Machine" as SM
component "Service Registry" as SR
component "Timer" as T

SM -down-> EB : state changed messages
SM -left-> PC : set state
EB -down-> SR : callService\nmessages
SR -up-> EB : serviceCalled\nmessages
T -left-> EB : periodic ticks
PC -right-> EB : fire messages
EB -left-> PC : call event listeners
@enduml


## Data model

## Configuration

## Entities

## Events

## Integrations

## Services

