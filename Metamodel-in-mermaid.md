```mermaid
classDiagram
    class GenAIOptimizedProcess["Core Domain: GenAI-optimized Process"] {
        +MainGoal: Generate high-quality code
        +OptimizeInformation()
        +HandleFeedback()
    }

    class DomainModeling["Subdomain: Domain Modeling"] {
        +CreateBusinessLogic
        +Validate()
        example: "Domain expert defines rules"
    }

    class BEAMAnalysis["Subdomain: BEAM Analysis"] {
        +AnalyzeEvents
        +Metrics
        example: "User patterns, performance"
    }

    class InfoManagement["Subdomain: Information Management"] {
        +DomainOverviewDocument
        +TypeScriptExtract
        +ArchitectureDocument
        example: "Centralized documentation"
    }

    class GenAIIntegration["Subdomain: GenAI Integration"] {
        +OptimizePrompts
        +GenerateCode
        example: "Context-based code generation"
    }

    DomainModeling --> InfoManagement : Contributes\nbusiness rules
    BEAMAnalysis --> InfoManagement : Provides\ninsights
    InfoManagement --> GenAIIntegration : Optimizes\ninformation
    GenAIIntegration --> GenAIOptimizedProcess : Delivers\nquality code
    GenAIOptimizedProcess --> DomainModeling : Feedback for\nimprovement

    DomainModeling .. BEAMAnalysis : Validates against\nevents
    InfoManagement .. GenAIIntegration : Continuous\noptimization