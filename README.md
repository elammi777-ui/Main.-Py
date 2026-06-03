main.py
import ast
from typing import Dict, Any, List
from fastapi import FastAPI, status
from pydantic import BaseModel, Field

app = FastAPI(title="Automated Code Architecture Evaluation Engine", version="1.0.0")

class CodeSubmission(BaseModel):
    code: str = Field(..., example="def process(data):\n    for x in data:\n        print(x)")

class EvaluationReport(BaseModel):
    status: str
    scores: Dict[str, int]
    total_score_pct: float
    critical_flags: List[str]

class RejectedReport(BaseModel):
    status: str = "Rejected"
    reason: str
    total_score_pct: float = 0.0

class CodeAnalyzer(ast.NodeVisitor):
    def __init__(self):
        self.metrics = {"nested_loops": 0, "blind_excepts": 0, "print_statements": 0, "logging_statements": 0, "generators": 0, "list_comprehensions": 0, "safe_gets": 0}
        self._current_loop_depth = 0

    def visit_For(self, node: ast.For):
        self._current_loop_depth += 1
        if self._current_loop_depth > 1: self.metrics["nested_loops"] += 1
        self.generic_visit(node)
        self._current_loop_depth -= 1

    def visit_While(self, node: ast.While):
        self._current_loop_depth += 1
        if self._current_loop_depth > 1: self.metrics["nested_loops"] += 1
        self.generic_visit(node)
        self._current_loop_depth -= 1

    def visit_ExceptHandler(self, node: ast.ExceptHandler):
        if node.type is None: self.metrics["blind_excepts"] += 1
        self.generic_visit(node)

    def visit_Call(self, node: ast.Call):
        if isinstance(node.func, ast.Name) and node.func.id == "print":
            self.metrics["print_statements"] += 1
        elif isinstance(node.func, ast.Attribute):
            if node.func.attr == "get": self.metrics["safe_gets"] += 1
            elif isinstance(node.func.value, ast.Name) and node.func.value.id == "logging": self.metrics["logging_statements"] += 1
        self.generic_visit(node)

    def visit_ListComp(self, node: ast.ListComp):
        self.metrics["list_comprehensions"] += 1
        self.generic_visit(node)

    def visit_Yield(self, node: ast.Yield):
        self.metrics["generators"] += 1
        self.generic_visit(node)

@app.post("/api/v1/evaluate", response_model=Any, status_code=status.HTTP_200_OK)
async def evaluate_code_endpoint(submission: CodeSubmission):
    try:
        root = ast.parse(submission.code)
    except SyntaxError as e:
        return RejectedReport(reason=f"SyntaxError on line {e.lineno or 'unknown'}: {e.msg}")

    analyzer = CodeAnalyzer()
    analyzer.visit(root)
    m = analyzer.metrics
    scores = {}
    critical_flags = []

    scores["1_algorithmic_complexity"] = 20 if m["nested_loops"] == 0 else 5
    if m["nested_loops"] > 0: critical_flags.append("POTENTIAL_O(N^2)_BOTTLENECK_DETECTED")
    
    scores["2_defensive_guarding"] = 20 if m["safe_gets"] >= 1 else 10
    scores["3_idiomatic_architecture"] = 20 if m["list_comprehensions"] >= 1 else 10

    if m["blind_excepts"] > 0:
        scores["4_state_and_exceptions"] = 0
        critical_flags.append("CRITICAL_BLIND_EXCEPTION_FOUND")
    else:
        scores["4_state_and_exceptions"] = 20 if m["logging_statements"] >= m["print_statements"] else 10

    scores["5_memory_management"] = 20 if m["generators"] >= 1 else 10
    total_score_pct = float(sum(scores.values()))

    return EvaluationReport(status="Success", scores=scores, total_score_pct=total_score_pct, critical_flags=critical_flags)
