# Contributing

Thanks for considering a contribution. This is an early-stage, dependency-free Python project.

1. Fork the repository and create a topic branch.
2. Install Python 3.10+ and run `python -m pip install -e .` from the repository root.
3. Add a focused test for the change. Use only synthetic configuration values.
4. Run `python -m unittest discover -s tests -v`.
5. Update the README if behavior or the public interface changes.
6. Open a pull request describing the problem, solution, limitations and test results.

Keep runtime dependencies at zero unless there is a compelling reason to change that goal. Avoid logging dotenv values, adding implicit file writes or introducing network calls. Prefer compatibility with the documented subset over silently guessing at unsupported syntax.

Bug reports should include a minimal synthetic example, Python version, expected result and observed result. Never attach a real `.env` file. See SECURITY.md for sensitive issues.
