# python-portfolio
arithmetic _formatter
def arithmetic_arranger(problems, show_answers=False):
    if len(problems) > 5:
        return "Error: Too many problems."

    first_row = []
    second_row = []
    lines = []
    answers = []c

    for problem in problems:
        parts = problem.split()
        if len(parts) != 3:
            return "Error: Invalid problem format."

        num1, operator, num2 = parts

        if operator not in ('+', '-'):
            return "Error: Operator must be '+' or '-'."

        if not (num1.isdigit() and num2.isdigit()):
            return "Error: Numbers must contain only digits."

        if len(num1) > 4 or len(num2) > 4:
            return "Error: Numbers cannot be more than four digits."

        width = max(len(num1), len(num2)) + 2

        first_row.append(num1.rjust(width))
        second_row.append(operator + num2.rjust(width - 1))
        lines.append('-' * width)

        if show_answers:
            answer = str(eval(problem))
            answers.append(answer.rjust(width))

    arranged_problems = '    '.join(first_row) + '\n' + \
                        '    '.join(second_row) + '\n' + \
                        '    '.join(lines)

    if show_answers:
        arranged_problems += '\n' + '    '.join(answers)

    return arranged_problems


# Test cases
problems = ["32 + 698", "3801 - 2", "45 + 43", "123 + 49"]
print(arithmetic_arranger(problems, True))
